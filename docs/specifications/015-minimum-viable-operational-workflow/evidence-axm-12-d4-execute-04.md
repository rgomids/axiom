# AXM-12 — D4-EXECUTE-04, Phase A preparation

Result: **PREPARATION_VALIDATED_AWAITING_FINAL_BINDING**. Attempt
`D4-EXECUTE-04-PREPARE`; qualification consumption **0 processes / 0 seconds**.
The [human option A](https://linear.app/rgomids/issue/AXM-12#comment-610262c7)
and [Phase A dispatch](https://linear.app/rgomids/issue/AXM-12#comment-2e97a63a)
were read back. Phase B was not executed, no real launch namespace/config/claim
or Execution was created, and the candidate was not activated.

## Confirmed cause and release contract

**HARNESS_CONTRACT_DEFECT.** At source
`089f0f9159af9200d56a83d9eeab7ab42e188995` (v0.25.0),
`internal/cli/execution_lifecycle.go:27` defines the list projection without
`projectId`; `cmd/lingo/execution_lifecycle.go:WorkflowList` scopes the store read
to the selected Project. The captured response has executionId, repositoryKey,
workItem (provider/resource/externalId), status, currentGate, revision,
createdAt and updatedAt. The DTO also allows optional lifecycleStage.
`cmd/lingo/execution_run.go:executionView` exposes Project, Workflow and
Work Item binding in stage status. `canonical_lifecycle_test.go` covers canonical
discovery and Work Item round trip. No versioned requirement for projectId in
this list DTO was found; no product defect or product correction is claimed.
Specs 007/015 and ADR-0037/0039 identity, cancellation and authority boundaries
remain unchanged.

The **same captured inventory**, without adding projectId, reproduces the old
failure `new Execution identity mismatch: projectId`. The candidate discovers
one new canonical ID and confirms detailed identity before inspector evidence.
It validates list types, duplicates, Repository, Work Item and launch window;
multiple new IDs remain an ambiguity even when one looks convenient. Optional
projectId must be consistent. Historical entries and terminal statuses are retained.

The frozen Execution snapshot digest differs from the authoring-document digest.
Its historical value was independently recomputed from retained ID/revision/stages;
current frozen Work Item content and selected Workflow were compared read-only.
The candidate checks exact snapshot identity as well as preserving every prior
stage check. Final binding must reobserve freeze inputs and resolved commands.

## Stub audit and correction boundary

The sealed PREPARE-02 observed-list cases omitted projectId from **expected**,
while the real config included it. Their lists also omitted status/currentGate/
revision/updatedAt, used noncanonical IDs and had no historical entries. Their
fake detail was already completed. Python timestamps differed in precision and
offset spelling from captured Go output, while remaining RFC3339-compatible.
The fake public CLI did provide separate list/stage wrappers. The hypothesis
that these sealed lists contained projectId was **not confirmed**. PREPARE-03
and EXECUTE-03 guard/permission checks did not repair the missing full replay.

Only `correlate`, `validate_stage` and `observe_execution` changed, plus stdlib
imports uuid/re. Launch, guard, claim, deduplication, supervisor, process identity,
cancellation, deadlines and cleanup functions are textually unchanged.
Transient detail failure stays unconfirmed under the existing poll/deadline;
a previously confirmed ID remains bound and inspector evidence is withdrawn
until detail is available. No new launch or inference retry is introduced.

| Artifact | SHA-256 |
| --- | --- |
| Historical / still effective scheduler | `a6ddf5287035a4bd84a1943ccd57c3596b7bc70ade3e76ec559637334dede52f` |
| Inert candidate scheduler / runner | `e9e1fc9371d5df3ed0f3f26bea133f8374208401ea5ab00fa3b013ea3a4e2cbd` |
| Unchanged guard | `7e32350b902e9637367628c611e18816d8c106beafed679ad0bc6dada6151121` |
| Candidate manifest | `832afc041f169ad4091c8ec2f8d292a2e96256fa22f41c827e9b7d11f1e5b5a6` |

Guard hashing uses UTF-8 `ast.get_source_segment`, without final newline.
The textual/structural diff, source function hashes, captured responses,
provenance, tests, manifests, candidate prompt/config/argv and recipe stay private.
The [sanitized structured record](evidence-axm-12-d4-execute-04.json) includes their checksums.

## Deterministic validation

C01–C22 passed within their recorded synthetic/unit scopes (35 recorded
cases/subcases). Invalid input rejection counts as the expected success.
Coverage includes historical-only/empty observations, ambiguity, malformed IDs/
timestamps/wrappers, wrong detailed Project/ID/Workflow/revision/digest, unavailable
detail, terminal state, revision/gate changes, optional inconsistent projectId,
process-identity gating and preservation of history. Safe-stop claims combine
unit pid/ticks/boot predicate checks with actual owned synthetic-runner stop;
no unknown real Execution was cancelled.

Full detached replay passed for success, failure, timeout, explicit stop,
ambiguous identity and temporary detail outage. It covered attempts progression,
inspector evidence gating, duplicate launch rejection, exit-code capture and
retained artifacts. Additional lifecycle tests covered hard operator deadline,
eight-way claim contention and orphan detection/reaping. Retained release
synthetic test binaries also completed with exit 0 and clean=true in isolated
state; these were copied, not rebuilt. An orphan-detection case correctly records
clean=false despite subsequent reaping; it is not rewritten as clean=true.

The unchanged guard passed 11 isolated synthetic-manifest checks with real
read-only Workflow selection. Eighteen complementary/composed checks cover
consumed attempt/retry, obsolete manifest, incompatible/expired authority,
duplicate dispatch, existing claim/namespace, changed scheduler/prompt/permissions/
config and insufficient decimal budget. The real consumed historical config is
still accepted by the isolated guard; the complementary control rejects it.
No authority/freshness capability is attributed to the guard alone. Real final
reference checks and their ordered timestamps are **NOT_RUN, Phase B only**.

## Preservation, limits and handoff

Host/architecture, expected local/remote input HEAD, binary hash/source, open
Draft PR #407, baseline CI, bindings revision 2 and subscription-login diagnostics
were observed without inference. Historical Execution `4e2727ad` remains
cancelled revision 5; its Attempt remains cancelled_before_spawn, and its claim,
worktree, refs and artifacts are retained. Fixture HEAD, clean status and absent
remote remain unchanged. Public inventory before/after remains the same two
Executions. Snapshots are bounded observations, not proof of universal absence
of transient effects.

The real namespace remains absent. Only the **candidate path** D4-EXECUTE-04 is
frozen under the existing operator-inputs scope. Operator descriptors and argv
are structurally unchanged, including Edit(//...), tools, dontAsk, Bash patterns,
MCP, setting-sources, cwd/environment, models and effort. The allowed historical
scheduler entrypoint still contains its original bytes. A separate Maestro
Phase B must explicitly preserve those bytes and activate the reviewed candidate
at that same entrypoint; no wrapper, symlink or permission expansion is prepared.

Historical/cumulative qualification consumption remains **3 Claude / 0 Codex /
164.31726124556736 seconds**. Numeric availability under option A is 5 processes
(2 Claude, 3 Codex) and 1500 seconds; it grants no execution authority in this run.
The existing Codex engineering executor and no-inference auth diagnostics are
outside that qualification ledger. No subagent or extra AI supervisor was started.

Final dispatch, effective activation, final manifest/guard and ordered pre-inference
timestamps remain for Maestro. Final fields are null, not fabricated. No real
qualification criterion or 47-row matrix result is promoted. Attempt 03 scoped
Edit result and PARTIAL initiation stand; general matcher UNVERIFIED. D3-C
T14/P-AC7 historic FAIL/deferral, D5 T11 human review and D6 delivery/acceptance
remain unchanged. NO-GO stands. No Linear publication or Cursor notification.

AWF-EVENT:v1
<!-- axiom-workflow-event:v1 -->

Completion event: `AXM-12:implement:D4-EXECUTE-04-PREPARE:completion`.
The full receipt is returned privately to Maestro for authorized publication.


## Phase B — 16 December 2026

Result: **BLOCKED_INITIATOR_PERMISSION_DENIAL** (`stage.blocked`). The frozen
pre-inference gate was read without rerunning it; all frozen hashes matched.
Input HEAD `db72cdc` was reconciled as the evidence-only successor of `73de8ef`,
with equal local/remote HEAD, Draft PR and successful input CI. No frozen
artifact, scheduler, permission setting, Workflow or product code was modified.

The initiator was invoked once with the exact bounded argv, cwd, environment
and frozen stdin. Its start was recorded after readiness. It wrote config
bytes identical to expected-config and launched the scheduler once. Public
inventory discovery and detailed binding confirmed Execution
`a76eeb50-fa95-4f70-9e0c-65b1d8d077f3`: **SCHEDULER_EXECUTION_CORRELATION_PASS**.
Project, Repository, Work Item, Workflow r1 and frozen snapshot digest matched.

The final operator JSON nevertheless recorded one Bash permission denial for
an unallowlisted inspection command. This became visible after it had already
launched the scheduler. The executor stopped on that observation through the
existing scheduler stop-request, after confirming ownership. No inspector,
retry, fallback or replacement tool invocation was performed by the executor.
Exit 0 from the initiator does not make this battery PASS.

The Execution is cancelled revision 7; Writer A is cancelled with
`group_stop_confirmed`. Writer B, reviewer and inspector are NOT_RUN. Writer A's
process was observed with canonical Attempt/Execution environment identity. It
created local commit `3e613d2389ac831e7a1e0ec27875054df4e7dace` before the stop;
that commit is retained, not promoted to a validated contribution. No registered
artifact or authenticated message file was observed. Integration stayed at the
fixture baseline; verify-final was not applicable. Historical Execution, claim,
worktree and refs remain preserved. Scheduler `clean=true`; all known process
PIDs were absent after stop. Snapshots remain bounded observations.

Consumption: **2 new Claude, 0 new Codex; 5 cumulative Claude, 0 Codex**.
Initiator elapsed 28.882677814 s. Exact Writer A lifetime was not captured;
the entire runner elapsed 39.81830033985898 s is charged as a conservative upper
bound. New charged time is 68.70097815385898 s; cumulative charged time is
233.01823939942634 s. Numeric balance is three Codex processes and at least
1431.29902184614102 s, with **no remaining execution authority** in this run.

The [Phase B structured Evidence](evidence-axm-12-d4-execute-04-phase-b.json)
records timestamps and bounded outcomes. Earlier Phase A statements above are
historical and remain unchanged. No 47-row criterion beyond observed correlation
is promoted. Scoped Edit history, D3-C deferral, D5 human review, D6 non-acceptance
and NO-GO remain unchanged. No Linear publication or Cursor notification.
Next gate: **REVIEW_AND_RECONCILIATION**; no automatic new attempt.

AWF-EVENT:v1
<!-- axiom-workflow-event:v1 -->

Completion event: `AXM-12:implement:D4-EXECUTE-04:completion`.
