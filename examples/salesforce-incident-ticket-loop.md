# salesforce incident ticket loop

Keep business-critical systems running 24/7 when incidents are tracked as Salesforce Cases. When an alert opens a Case, the loop works it like a good on-call engineer: read the Case, pull the service's telemetry, run the runbook most likely to clear the breach, verify the service against its SLO, and either resolve and document the Case or hand it to a human. The deterministic work is the runbooks, the RBAC scope, and the SLO check, not the model … the model only investigates and picks the next runbook.

This mirrors how production incident loops are built: *investigate-and-recommend with human-approved execution*, e.g. [Salesforce Agentforce IT Service](https://www.salesforce.com/news/stories/agentforce-it-service-announcement/) on the Case layer and an SRE agent like the AWS DevOps Agent reading and writing the Case over MCP. Full autonomy is not the bar … on IBM's ITBench the best models resolve only 13.8% of SRE scenarios end to end, so a good loop scopes itself to known incident classes with runbooks and escalates the rest.

```text
┌───────────────────────────────────────────────────────────────────────┐
│ [2] PROBLEM   24/7 critical systems; incident cases worked fast       │
├───────────────────────┬─────────────────────────┬─────────────────────┤
│ [3] TRIGGER           │ [1] GOAL                │ [6] LIMITS          │
│ alert opens a case;   │                         │ SLA time budget;    │
│ one case per run      │ SLO/health signal       │ confidence; max     │
│                       │ back green, case        │ steps; kill switch  │
│ [4] ACTIONS           │ documented + closed     │ [7] CONTROL         │
│ read case via MCP,    │                         │ low-risk: auto;     │
│ run runbooks; risky   │ (the success check)     │ risky: approve;     │
│ needs approval; RBAC  │                         │ verify SLO, else esc│
│ [5] STATE             │                         │ [9] MODEL & PROMPT  │
│ case timeline; CMDB   │                         │ investigates, picks │
│ runbooks tried + lib  │                         │ runbook; swappable  │
├───────────────────────┴─────────────────────────┴─────────────────────┤
│ [8] OBSERVABILITY   case trace + why/how, MTTR, SLA; alerts           │
└───────────────────────────────────────────────────────────────────────┘
```

## The fields

### [1] Goal

Done = the service's SLO/health signal is back green **and** the Case is documented (root cause + actions in the Activity feed) and closed. Deterministic, no judgment call … the SLO is the source of truth, not the model's hunch that it "looks fixed". The signal comes from the monitoring system, which the loop can read but not write or silence, so the only way to a green gate is a service that is actually green. Verifying mitigation against the health signal is what separates a real resolution from a hopeful one, and it is what the loop checks after every runbook. Green also means only *mitigated*: whether the incident points at something that shouldn't be able to happen again is a human's call, carried by the escalation and the documented timeline, not by the gate.

```python
from dataclasses import dataclass

@dataclass
class GateResult:
    passed: bool
    detail: str           # what's still breaching, handed to the model

def gate(case) -> GateResult:
    health = check_slo(case.service)             # the SLO signal, not an opinion
    if not health.green:
        return GateResult(False, health.summary)            # still breaching
    if not documented(case):                                # root cause + actions logged
        return GateResult(False, "service green but case not documented")
    return GateResult(True, "SLO green and case documented")
```

### [2] Problem

Business-critical systems must run 24/7, and incidents arrive as Cases at all hours. First-response is largely runbook-driven toil: correlate the alerts, pull telemetry, run known diagnostics and known fixes (restart, scale, reroute, roll back), document, escalate if stuck. The loop handles the routine, known-class incidents; deciding novel architecture or accepting risk on a major incident stays human (the same boundary Salesforce draws by gating major-incident promotion behind a human approval).

### [3] Trigger

An alert (CloudWatch, Datadog, PagerDuty, …) opens or routes to a Salesforce incident Case; a human approval decision re-enters the same Case as a new run. One unit of work = one Case. A per-service lock so two runbooks don't fight the same system; unrelated Cases run in parallel. Parallelism has a hard human ceiling here that compute doesn't set: every risky step and every escalation lands on one on-call rota, so the loop's real capacity is what that rota can absorb … which is why the escalation-budget alert in [8] pages, and why the confidence threshold in [6] is tuned against on-call load rather than resolve rate alone.

```python
# Unit of work = one incident Case. An alert opens/routes it; one in-flight
# response per service so two runbooks don't fight the same system.
def on_case(case) -> dict:
    return {"case_id": case.Id, "service": case.Service__c,
            "severity": case.Severity__c, "opened_at": case.CreatedDate}
```

### [4] Actions

The loop reads the Case over the Salesforce **MCP** server (`soql_query`) and writes findings back to the Activity feed (`create_sobject_record`) … the actual AWS-DevOps-Agent-to-Agentforce pattern. Remediation runs through approved **runbooks**, never ad-hoc shell. Permissions are scoped per step, the way production AI-SRE does it: read-only diagnostics auto, a pod restart notifies, a DB failover or rollback needs explicit human approval. RBAC/IAM bounds the blast radius to the affected service (AWS calls this an Agent Space), and the kill switch lives at the orchestration layer, not in the prompt. That placement is the whole safety argument at 3am: a runbook allowlist and a risk gate in the system prompt are rules a confident run works around, while an unscoped credential simply isn't there to use. So the approval requirement on `RISKY`, the RBAC scope, and the kill switch are all things the run cannot reach, and the model's contribution stays a *proposal* … a runbook id checked against the library before anything executes.

```python
# Read the case over Salesforce MCP; remediate only through approved runbooks.
# Per-step permissions: diagnostics auto, restart notifies, failover needs a human.
RISKY = {"failover", "rollback", "scale_down", "drain_node"}

def read_case(mcp, case_id):
    return mcp.call("soql_query", q=f"SELECT Subject,Service__c,... FROM Case WHERE Id='{case_id}'")

def post_findings(mcp, case_id, note):
    mcp.call("create_sobject_record", sobject="CaseComment",
             fields={"ParentId": case_id, "CommentBody": note})    # the Activity feed

def run_runbook(case, runbook, params):
    if runbook.id in RISKY and not approved(case, runbook, params):
        raise NeedsApproval(runbook, params)                       # human decides risky steps
    assert_in_scope(case.service, runbook.targets)                 # RBAC blast radius
    return runbook.execute(case.service, params)
```

### [5] State

The Salesforce Case is the system of record … its Activity feed is the append-only timeline. The CMDB / Service Graph supplies topology (what depends on what) for correlation. Locally: which runbooks were tried and their outcome (failure memory, so a known-useless step isn't repeated), and the runbook library itself is reusable memory across incidents.

What none of those hold is the on-call rota's tribal knowledge … the service quirks, the fix that has always been done by hand, the reason last quarter's outage was different. Until it exists as a runbook the loop can select, it isn't state: every incident that turns on it escalates, which is exactly the backlog [7] hands back to the runbook library.

```python
class Incident:
    def __init__(self, case_id, service, mcp):
        self.case_id, self.service, self.mcp, self.tried = case_id, service, mcp, {}
    def record(self, runbook_id, outcome, ts):
        self.tried[runbook_id] = outcome
        post_findings(self.mcp, self.case_id, f"[{ts}] {runbook_id}: {outcome}")  # SFDC = record
# correlation topology comes from the CMDB / Service Graph; the runbook
# library is reusable memory across incidents
```

### [6] Limits

The hard stops, designed in before the incident storm:

- **SLA time budget** ≫ mitigate within the SLA for the severity or page a human; at 24/7 the clock is the real boss.
- **confidence + max steps** ≫ act only above a confidence threshold; cap remediation attempts, then escalate.
- **kill switch** ≫ enforced at the orchestration / RBAC layer, not by asking the model nicely.

The SLA clock and the step counter are the harness's, not the run's: a plan cannot request a sixth step or argue that this incident deserves more time.

```python
SLA_SECONDS = {"P1": 900, "P2": 3600}    # mitigate within SLA or page a human
CONFIDENCE  = 0.7                         # act only above this; else escalate
MAX_STEPS   = 5

def sla_breaching(case, now): return now - case.opened_at > 0.8 * SLA_SECONDS[case.severity]
def no_progress(prev, detail): return prev is not None and prev == detail
# the kill switch is enforced at the orchestration/RBAC layer, not in the prompt
```

### [7] Control

After each runbook + SLO check (Progressive Authorization, the way Google SRE frames it): a low-risk step runs automatically; a risky step is proposed and waits for human approval; SLO green and held → document and close the Case; no-progress or capped or SLA-breaching → escalate and page with the full timeline. Never execute a risky action without approval; never close without the SLO green.

Every step carries what the last one changed … the SLO detail and the `tried` map … so a repeat pick has to argue against evidence the loop already holds, and `no_progress` stops the run outright when a step leaves the breach exactly as it was. And when escalations cluster on one incident class, the fix is a new runbook in the library, not a longer prompt: what the loop keeps escalating is the backlog for the runbook library.

```python
def handle(incident, case, runbooks, now) -> str:   # SLA, CONFIDENCE, MAX_STEPS from [6]
    prev = None
    for step in range(MAX_STEPS):
        if sla_breaching(case, now()):
            return escalate(case, reason="approaching SLA")         # page on-call
        plan = next_step(incident, runbooks)        # [9] investigate -> pick a runbook
        if plan["confidence"] < CONFIDENCE:
            return escalate(case, reason="low confidence", plan=plan)
        runbook = runbooks[plan["runbook_id"]]      # resolve the approved runbook
        try:
            run_runbook(case, runbook, plan["params"])              # [4] auto, or…
        except NeedsApproval as a:
            return escalate(case, approval=a)                       # risky -> approval re-enters via [3]
        result = gate(case)                         # [1] SLO green + documented?
        incident.record(plan["runbook_id"], result.detail, now())
        if result.passed:
            close(case); return "resolved"
        if no_progress(prev, result.detail):        # stuck -> escalate
            break
        prev = result.detail
    return escalate(case, reason="not mitigated")
```

### [8] Observability

Per Case: the runbooks run and **why** (and which options were rejected … Google's transparency-over-black-box principle), telemetry snapshots, SLO results, decisions, time-to-mitigate, approvals, escalation. Metrics: auto-resolve rate, MTTR, SLA compliance, escalation rate, steps per incident. Watch the gate too, because this one erodes quietly: an SLO threshold loosened after a noisy quarter lifts the auto-resolve rate without a single service improving. So track reopen rate within 24h and repeat incidents per service beside it … cases closed green that come back are the signal that the check, not the loop, moved. Alerts: a service failing repeatedly, SLA budget exceeded, any action attempted outside RBAC scope, reopen rate rising while auto-resolve climbs.

```python
import logging, collections
log = logging.getLogger("incident")
metrics = collections.Counter()

def trace(case, step, plan, result, decision):
    log.info("incident", extra={                   # one structured record per step
        "case": case.Id, "service": case.service, "step": step,
        "runbook": plan["runbook_id"], "rationale": plan["rationale"],   # why + what was ruled out
        "slo": result.detail[:200], "decision": decision, "elapsed_s": elapsed(case),
    })
    metrics[decision] += 1                         # resolved / escalated / stopped

def check_alerts():
    runs = sum(metrics.values())
    if runs and metrics["resolved"] / runs < 0.5:            # too few auto-resolved
        page("incident: auto-resolve rate < 50%")
    if metrics["escalated"] > ESCALATION_BUDGET:             # on-call drowning
        page("incident: escalations over budget")
# headline metrics: auto-resolve rate, MTTR, SLA compliance, escalation rate, steps/case
```

### [9] Model & Prompt

The model never runs commands and never writes to Salesforce directly. It investigates … reads the Case and the telemetry … and picks the next runbook from the approved library, with a confidence and a one-line rationale. Wire it behind one adapter, force JSON, validate it, and check the chosen runbook actually exists before acting on it. The runbooks, the SLO check, and RBAC are the source of truth, so a single mid-tier model is plenty; swap it without touching the rest of the canvas.

A stronger model raises what fraction of incidents get a confident, correct runbook pick, and little else on this canvas. The approval gate on risky actions, the RBAC scope, and the SLA clock encode what the business will tolerate on a critical service … not a capability gap … so they survive every upgrade. The one thing worth re-tuning after a swap is `CONFIDENCE`, since it was calibrated against a particular model's calibration.

```python
import json
MODEL = "your-mid-tier-model"     # runbooks + SLO + RBAC are the source of truth; small is fine

def call_model(model: str, system: str, user: str) -> str:
    return llm.complete(model=model, system=system, user=user)   # the one provider-specific line

def ask_json(model, system, user, *, keys, retries=2) -> dict:
    for _ in range(retries + 1):                  # make the model return parseable JSON
        raw = call_model(model, system, user)
        try: obj = json.loads(raw[raw.index("{"): raw.rindex("}") + 1])
        except (ValueError, json.JSONDecodeError): obj = {}
        if all(k in obj for k in keys): return obj
        user += f"\n\nReturn ONLY JSON with keys {keys}."
    raise ValueError("no valid structured output")

SYSTEM = """You are first responder for one incident, tracked as a Salesforce Case on a
business-critical service. You do not run commands or write to Salesforce. Given the case
and the latest telemetry, choose the next runbook and parameters from the approved library,
with a confidence (0-1) and a one-line rationale (including what you ruled out). Prefer the
least-risky step that could clear the SLO breach; if nothing safe is likely to help, return
confidence 0 so the loop escalates."""

def next_step(incident, runbooks) -> dict:        # runbooks: {id: runbook}
    user = (f"Case: {incident.summary()}\nTelemetry: {incident.telemetry()}\n"
            f"Tried: {incident.tried}\nRunbooks: {list(runbooks)}")
    plan = ask_json(MODEL, SYSTEM, user,
                    keys=["runbook_id", "params", "confidence", "rationale"])
    assert plan["runbook_id"] in runbooks, "model picked an unknown runbook"   # never trust the id
    return plan
```

The snippets are illustrative skeletons, not a framework … the runbooks and the SLO do the work deterministically; the loop only investigates, picks the next step, gates risk behind a human, and stops the moment the service is green and the Case is documented, or escalates fast.

## Resources

- [Salesforce Agentforce IT Service](https://www.salesforce.com/news/stories/agentforce-it-service-announcement/) … agent-first ITSM with an agentic CMDB (GA Oct 2025).
- [AWS DevOps Agent + Salesforce MCP](https://aws.amazon.com/blogs/devops/automating-incident-investigation-with-aws-devops-agent-and-salesforce-mcp-server/) … agent reads and writes the Case over MCP.
- [Google SRE: agentic AI principles](https://cloud.google.com/blog/products/devops-sre/how-google-sre-is-using-agentic-ai-to-improve-operations) … transparency, RBAC, SLOs, progressive authorization.
- [IBM ITBench](https://github.com/itbench-hub/ITBench) … benchmark; top models resolve only 13.8% of SRE scenarios.
