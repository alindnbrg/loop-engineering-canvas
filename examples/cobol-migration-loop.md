# cobol migration loop

Translate a COBOL estate to Java, one program at a time, without hand-verifying every translation. There is no general semantic-equivalence oracle for legacy COBOL … so the loop builds its own: a [characterization](https://en.wikipedia.org/wiki/Characterization_test) corpus of recorded production inputs and outputs, replayed deterministically against each candidate. The replay harness proves equivalence, a shadow run confirms it on live traffic, and the model's only job is to write and refine the Java. The gate is the hard part here, and the loop says so: a program whose recorded cases cover too little of its behavior is not eligible … it goes back to humans to record more, because a translator can only be trusted as far as its equivalence check reaches.

```text
┌───────────────────────────────────────────────────────────────────────┐
│ [2] PROBLEM   a COBOL estate; each program re-proven by hand … toil   │
├───────────────────────┬─────────────────────────┬─────────────────────┤
│ [3] TRIGGER           │ [1] GOAL                │ [6] LIMITS          │
│ estate queue in call  │                         │ corpus coverage     │
│ graph order; one      │ byte-equal replay of    │ floor; max refines; │
│ program per run       │ every recorded case,    │ budget; no-progress │
│                       │ then shadow parity      │                     │
│ [4] ACTIONS           │ on live traffic         │ [7] CONTROL         │
│ write Java; compile;  │                         │ green->PR+shadow;   │
│ replay corpus; open   │ (the success check)     │ red->refine; thin   │
│ PR; shadow deploy     │                         │ corpus->humans      │
│ [5] STATE             │                         │ [9] MODEL & PROMPT  │
│ program status;       │                         │ translates one      │
│ corpus (system-only); │                         │ program; refines on │
│ idiom library + log   │                         │ counterexamples     │
├───────────────────────┴─────────────────────────┴─────────────────────┤
│ [8] OBSERVABILITY   divergences, corpus coverage, shadow parity; cost │
└───────────────────────────────────────────────────────────────────────┘
```

## The fields

### [1] Goal

Done = the candidate Java compiles and reproduces the recorded behavior of the COBOL program **byte-equal** (after canonicalizing incidentals like timestamps and padding) on every case in its characterization corpus … then holds parity in a shadow run against live traffic before a human cuts over. Two stages, both deterministic: offline replay proves equivalence on everything recorded, online shadowing catches what recording missed. Neither stage is reachable from inside the run … the corpus is system-only in [5] and the shadow comparison happens in the deployment path, so the only way to pass is to translate correctly. Correctness here means *behaves like the original*, not *is right* … characterization tests are change detectors, and for a system whose spec is its behavior, that is exactly the check you want. It says nothing about whether a rule the COBOL enforces still *should* be enforced, which is why a divergence goes to a human to rule on rather than to the model to fix. The corpus **is** the gate, so the gate is only as strong as the corpus: the loop can be trusted on the next program only as far as its recorded cases reach, which is why eligibility is checked before anything else and why the corpus has its own write rules in [5].

```python
from dataclasses import dataclass

@dataclass
class GateResult:
    passed: bool
    detail: str            # the first divergent cases, handed to the model on a refine

def gate(program, candidate, corpus) -> GateResult:
    if corpus.branch_coverage(program) < MIN_COVERAGE:     # [6] a thin corpus can't vouch for anything
        return GateResult(False, "corpus too thin: needs recorded cases, not a better translation")
    if not compiles(candidate):
        return GateResult(False, compiler_errors(candidate))
    diverging = [c for c in corpus.cases(program)
                 if canonical(run_java(candidate, c.input)) != canonical(c.recorded_output)]
    if diverging:
        return GateResult(False, describe(diverging[:5]))  # concrete counterexamples, not opinions
    return GateResult(True, f"byte-equal on {len(corpus.cases(program))} recorded cases")
```

### [2] Problem

Thousands of COBOL programs, each carrying decades of undocumented business rules, and every migration project stalls on the same step: proving that the new code behaves like the old. Translating one program by hand yields a translation; this loop is the translator … but its reach across the estate is bounded by its equivalence check, and building that check is the real engineering. Recurring unit of work: one program proven behaviorally equivalent. Humans own which programs migrate and in what order, when a divergence is a bug in the original worth keeping or fixing, and the cutover itself. What has no recorded behavior cannot enter the loop.

### [3] Trigger

The estate is the order book, drained in call-graph order … leaf programs first, so a program's dependencies are already migrated (or stubbed) when its turn comes. One unit of work = one program against one frozen snapshot of its corpus. Per-program lock; unrelated programs translate in parallel. Translation throughput is never the estate's constraint: every green program waits on a `SHADOW_PARITY_DAYS` window and then on a human throwing the switch, so the queue in front of cutover, not the queue in front of the model, sets how fast the estate actually moves.

```python
def order_book(estate, state) -> list:
    ready = [p for p in estate.call_graph_leaves_first()
             if state.status(p) in ("pending", "failed_retryable")]
    return [{"program": p, "corpus_rev": state.corpus_snapshot(p)} for p in ready]
```

### [4] Actions

The loop may write Java in a **fresh worktree**, compile it, replay the corpus, open a PR, and deploy a green candidate to a **shadow** environment that mirrors production traffic read-only. It may **not** touch the COBOL source, write to the corpus (recorded cases are evidence … an agent that can edit the evidence can fake the verdict), merge, or cut over. Authority caps at *open PR plus shadow deploy*; a human owns the switch. Each of those is a wall rather than a written rule, and the corpus is the one that matters most: a prompt saying "don't edit the recorded cases" holds until the run where deleting one diverging case is the cheapest path to green. `assert caller_is_recorder()` in [5] is why that path doesn't exist, and the zero-agent-writes alert in [8] is the proof it stayed shut.

```python
def assert_in_scope(changed: list[str]) -> None:
    stray = [p for p in changed
             if not p.startswith("java/") or p.startswith("corpus/") or p.startswith("cobol/")]
    if stray:
        raise PermissionError(f"out-of-scope changes: {stray}")   # corpus and COBOL are read-only

def shadow_deploy(program, candidate) -> None:
    # candidate receives a mirrored copy of live inputs; its outputs are compared, never used
    deploy(candidate, env="shadow", traffic="mirror", side_effects="discard")
```

### [5] State

Per-program status and corpus snapshot, the divergence history, and an **idiom library**: the translation patterns that made earlier programs green (COMP-3 to `BigDecimal`, `REDEFINES` to explicit views, EBCDIC collation quirks). That library is the loop's compounding asset … later programs hit fewer refines because the counterexamples of earlier ones already taught the recurring idioms. Write rules are strict: the corpus is **system-only**, recorded from production instrumentation; the agent writes translation outcomes; the audit log is append-only.

What is *not* yet state is the real starting cost of this loop. Decades of business rules sit in the COBOL's behavior, in retired developers' heads, and in change tickets nobody kept, and only the part reachable as recorded production cases counts here. That is the whole reason eligibility in [6] is a coverage floor and not a confidence score: a thin corpus isn't a weak gate to compensate for elsewhere, it is missing state, and recording more cases is the only fix.

```python
class State:
    def status(self, program) -> str: ...
    def corpus_snapshot(self, program) -> str: ...          # frozen per run; replays are reproducible

    def remember(self, program, outcome, idioms_used):      # agent-writable
        self.db.execute("INSERT INTO attempts VALUES (?,?,?,datetime('now'))",
                        (program, outcome, ",".join(idioms_used)))

    def record_case(self, program, case):                   # SYSTEM-ONLY: production recorder path
        assert caller_is_recorder(), "agents never write the corpus"
        self.db.execute("INSERT INTO corpus VALUES (?,?,?)",
                        (program, case.input, case.output))
```

### [6] Limits

- **corpus coverage floor** ≫ below `MIN_COVERAGE` branch coverage of the COBOL under replay, the program is ineligible … the honest stop, because a green gate over a thin corpus proves nothing.
- **max refines per program** ≫ a few counterexample-driven attempts, then escalate.
- **no-progress** ≫ the same case still diverging after a refine means the model is stuck; stop, don't grind.
- **budget per program and per day** ≫ estates are large; spend where programs are converging.
- **shadow divergence freeze** ≫ any divergence during shadowing freezes that program's cutover eligibility until a human rules on it.

The coverage floor is the only stop here that fires on the *gate's* weakness rather than on the loop's behavior, and it runs inside `gate()` ahead of the compiler, where no draft can argue past it. The rest are the harness's counters: a program cannot buy a fifth refine or shorten its own parity window.

```python
MIN_COVERAGE = 0.8          # of COBOL branches exercised by recorded cases
MAX_REFINES = 4
SHADOW_PARITY_DAYS = 14     # divergence-free days before cutover eligibility

def no_progress(prev_diverging: set, diverging: set) -> bool:
    return prev_diverging is not None and diverging >= prev_diverging   # nothing fixed
```

### [7] Control

- **corpus too thin** → route to humans to record more cases … the gate needs work, not the translation.
- **green** → open PR, record the idioms that worked, enter shadow.
- **shadow parity for the window** → mark cutover-eligible; a human throws the switch.
- **shadow divergence** → freeze, escalate with the live counterexample … it becomes a new recorded case (via the system recorder, never the agent).
- **red** → hand the divergent cases to the model, refine, within the caps. The counterexamples ride along every time; a refine without them is a re-roll on the same program.
- **stuck or capped** → escalate with the residual divergences.

When the same divergence class recurs across programs … packed-decimal rounding, collation order … the durable fix is a new entry in the idiom library in [5], which every later program picks up before its first model call. A recurring divergence is idiom-library work, not prompt work.

```python
def run_unit(unit, state, budget) -> str:
    program, corpus = unit["program"], load_corpus(unit["corpus_rev"])
    candidate, prev = draft_translation(program, state.idioms()), None       # [9]
    for _ in range(MAX_REFINES + 1):
        if budget.exhausted():
            return "stopped: budget"
        result = gate(program, candidate, corpus)                            # [1]
        if result.passed:
            state.remember(program, "green", idioms_in(candidate))
            open_pr(program, candidate); shadow_deploy(program, candidate)   # [4]
            return "shadowing"
        if "corpus too thin" in result.detail:
            escalate(program, need="recorded cases"); return "ineligible"    # fix the gate, not the code
        diverging = case_ids(result.detail)
        if no_progress(prev, diverging):                                     # [6]
            break
        prev = diverging
        candidate = refine_translation(candidate, result.detail)             # [9] counterexamples in, Java out
        budget.charge(last_call_tokens())
    state.remember(program, "failed", [])
    escalate(program, need="human translation review")
    return "escalated"
```

### [8] Observability

Per run: the program, corpus revision and coverage, cases replayed, each divergence (case, expected, got), refines, cost, and the PR or escalation. Estate-level: burn-down of programs by status, refines per program (should fall as the idiom library grows), shadow-parity days, and the number a dashboard must show as zero … agent writes to the corpus. Watch the gate's strength alongside the burn-down: coverage per program at the moment it passed, and how many shadow divergences landed on programs the replay had called green. Rising shadow divergences on green programs means the corpus is vouching for less than it appears to, which no green replay rate will reveal on its own. Alerts: shadow divergence, coverage regression in a corpus, budget exceeded, any out-of-scope write.

```python
def trace(unit, result, decision, cost):
    log.info("cobol-loop", extra={
        "program": unit["program"], "corpus_rev": unit["corpus_rev"],
        "coverage": coverage_of(unit), "divergences": result.detail[:200],
        "decision": decision, "cost_tokens": cost,
    })
    metrics[decision] += 1

def check_alerts():
    if metrics["corpus_writes_by_agent"] > 0:      # must stay zero, by construction and by alarm
        page("cobol-loop: agent wrote to the corpus")
    if metrics["shadow_divergence"] > 0:
        page("cobol-loop: shadow divergence, cutovers frozen")
```

### [9] Model & Prompt

The model translates one COBOL program to Java and refines against **concrete counterexamples** … input, expected output, actual output … never against a reviewer's opinion. It receives the program, the idiom library from [5], and on a refine the diverging cases; it returns Java only. The replay harness is the source of truth, so the model stays mid-tier and swappable; a stronger model just converges in fewer refines.

That is the honest scope of a model upgrade here: `MAX_REFINES` drops, and the gnarliest programs stop being the ones that exhaust their refines and escalate. Everything that makes this loop trustworthy … the corpus, the coverage floor, the system-only write rule, the shadow window, the human cutover … encodes what the estate demands rather than what the model lacks, and none of it is earned back by a better engine.

```python
SYSTEM = """You translate one COBOL program to Java. Behavioral equivalence is the only
measure: your output will be replayed against recorded production cases and must match
byte-for-byte after canonicalization. Preserve observed behavior exactly, including
oddities … do not fix, modernize, or improve logic. Apply the provided idiom mappings
for numeric types, REDEFINES, and collation. Output only Java source, no prose."""

def refine_translation(candidate: str, divergences: str) -> str:
    user = f"Current translation:\n{candidate}\n\nDiverging cases (input, expected, got):\n{divergences}"
    out = strip_code_fences(call_model(MODEL, SYSTEM, user))
    assert parses_java(out), "model returned invalid Java"   # cheap guard; the replay is the real gate
    return out
```

The snippets are illustrative skeletons, not a framework … the point is that the replay harness and the shadow run carry the proof of equivalence, and the model only writes the code that has to pass them.

## Resources

- [Characterization tests](https://en.wikipedia.org/wiki/Characterization_test) … Feathers' change detectors; the historical oracle this gate is built on.
- [Differential testing](https://en.wikipedia.org/wiki/Differential_testing) … same input to two implementations, diff the outputs; the shadow stage in one line.
- [GitHub Scientist](https://github.com/github/scientist) … the run-both-and-compare pattern for refactoring critical paths on live traffic.
- [AWS Transform for Mainframe](https://aws.amazon.com/transform/mainframe/) … agentic mainframe modernization with traceability back to the original source.
- [IBM watsonx Code Assistant for Z](https://www.ibm.com/products/watsonx-code-assistant-z) … COBOL analysis, refactoring, and transformation tooling.
