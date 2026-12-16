# AXM-12 — D4-PREPARE-01

**BLOCKED_PREPARATION / NO-GO**, 2026-12-15, ubuntu-arm-01 Linux arm64.
Zero qualification processes and zero qualification seconds consumed. No real
`workflow run`, native operator, model probe, retry or D4 qualification was run.
Preparation produced a private fixture and published an immutable local Workflow;
it does not establish functional qualification or backend acceptance.

## Authority and baseline

The canonical [D4 decision](https://linear.app/rgomids/issue/AXM-12#comment-2294501f)
was recovered before changes, full comment identity
`2294501f-2936-4954-b68d-f62cfd859bfc`. D4 authorizes preparation and a separately
gated five-process qualification. D2 was not used. The existing NO-GO remains.

Evidence branch and remote matched entry
`9493d48ae307093f6afc9b6fb594e85a30cadcfe`; PR #407 was open/Draft with passing
entry checks. Tag v0.25.0 resolved to
`089f0f9159af9200d56a83d9eeab7ab42e188995`. Installed binary SHA256:
`19eb8a14e452937c212d1940152128cf0b9342dd7c6a13ead6d3d3bb1f23c4c4`.
Public version and verified installed documentation matched the release. The
installed Markdown guides and man command index, Specs 007/015, their Plan/Tasks,
ADR-0037/0039, #278 and historical R1 Evidence informed this preparation.
Host and working paths matched the dispatch; lab owner grokbot, mode 700,
154 GiB available. Every configuration read/write used explicit absolute lab
`LINGO_STATE_ROOT` and `LINGO_PROJECTS_ROOT`.

Both bindings remain enabled at revision 2. Public auth diagnostics observed
Claude subscription method claude.ai (2.1.312) and Codex chatgpt (0.165.0), with
executable digests retained privately. These diagnostics launched no inference;
model/effort usability remains unproven until real dispatch.

## Deterministically prepared

Project `470991da-081b-467d-ad97-ad32f9a3a463` now also binds repository key
`d4-same-repository` to a new private independent clone with no remotes. Its
preparation baseline is `d42a34097e3bb8f019441d2d66ecf317ed962c54`.
Only preparation contracts and a scaffold test were added; neither writer's
implementation exists. These preparation commits are not managed-writer proof.

New Workflow: `ubuntu-t12-d4-same-repository`, revision **1**, digest
`43f77fdcb64390d590f13cf556ba8b4bc78604e448dea52408eea06ac969b003`.
Public validation, exact preview/apply and full read-back succeeded. It remains
**unselected**. Historical `ubuntu-t12` r1 and its selected digest
`80b733ae0281f99c4b5f6714db078952580242dbd7fd6b05e623adb86f550df8`
remain unchanged and were read back independently.

One DAG Stage, concurrency 2, has writer-a (Claude claude-haiku-5-5), writer-b
(Codex gpt-6.1-sol, depends on A), reviewer (Codex gpt-6.1-sol, depends on both).
All use the same Repository, effort low, timeoutSeconds 300, maximumAttempts 1.
The reviewer has no repository-write effect; its protocol output remains allowed.
This is an intended effect envelope, not OS confinement under ADR-0039.

The private manifest contains complete effective instructions and contracts:
A supplies label formatting; B supplies its production consumer and integration
tests; the reviewer verifies the accepted integrated result. Separate owned files
reduce accidental conflicts. Axiom's automatic enrollment counts dependent
writers; the principal integrates each successful contribution before releasing
its dependents. Source commits may come from writers or the bounded principal
source-capture exception, followed by principal-controlled integration commits.
No validation script creates commits, messages or successful agent artifacts.

Schema-2 Stage `validators` of kind `command` / policy `builtin-sdd-v1` contain
`argv`, `timeoutSeconds: 30`, `effectCeilings: [validation_command]` for
`go test -count=1 ./...` and `go vet ./...`, with the installed Go absolute path.
They map to frozen StageSpec `commands`; `validation_command` is an effect kind,
not a standalone Workflow field. No per-agent commands property is invented.
Collection runs commands after successful process/output collection in the
attempt workspace; integration reruns them in the target before unblocking.
Failure or unknown outcome stops successors; command authority is separately
required. These command timeouts extend CLI wall time beyond inference intervals.

## Messages and source scope

The launch packet supplies ExecutionID, AttemptID, AgentID, RunnerGeneration,
private send/receive directories and dependency artifact provenance. Candidates
are bounded typed JSON files; the engine derives sender/Attempt/runtime/fence,
commits canonical messages and delivers only to the addressed agent. Canonical
coordination list/show are public reads; coordination publish is retired.
Message text never grants authority or proves delivery by itself.

A `result` message to not-yet-started B is supported and delivered when B starts.
B must verify the canonical sender/Attempt/generation and dependency artifact,
consume A's contract and send authenticated `result` acknowledgements to A and
the reviewer. A does not wait. A late `answer` is rejected after the original
asking Attempt ends, so result content explicitly references the consumed
message instead of inventing a replyTo relationship. The reviewer reads canonical
messages and artifact provenance; reading B's response by terminal A is not
claimed. Real exchange and receipt remain NOT_RUN.

The product binds one WorkItemLink per Execution. `target` supplies that shared
identity to all declaring agents; `agent.repository` independently selects the
workspace. R1 assigned the same library target to a CLI-bound agent, had only
one writer per Repository and requested no concrete exchange. These contracts
explain why its exit-zero result does not demonstrate messages or same-repository
commits. No defect is established by those gaps alone, and no blanket assertion
that every R1 behavior is correct is made.

Public inventory and deterministic assertions confirm distinct existing library
and CLI #1 links with their corresponding Repository keys/resources. There is
no integration Work Item link. This is **link inventory/source mapping evidence
only**, not a real multi-repository source-scope proof or an automatic filter.
A separate real multi-repo proof remains outside this grant.

## Blocking prerequisites

1. **No coherent linked integration Work Item.** The new private integration
   contract is fixture data, not an Axiom identity. The public interface accepts
   existing GitHub Work Items, not local/offline imports. A preview can link the
   old library #1 to the new Repository, but its existing scope is exactly
   FormatLabel plus its two files; the production consumer adds scope. That
   preview was not applied. Creating/updating a real Issue is outside this
   dispatch. No synthetic link was inserted into any store. Maestro must resolve
   the target identity/scope before dispatch; a product capability change is not
   implied or authorized.
2. **Native scheduling is not frozen/validated.** Public run waits synchronously
   for Engine.Run. Three sequential 300-second agents plus checks cannot be
   assumed to fit the initiating operator's 300-second limit. A detached OS runner
   with both operators bounded separately is proposed in the private recipe, but
   detachment under the native tool/session lifecycle and exact native launch
   argv/permissions have not been deterministically established. No public async
   flag or daemon is claimed. This remains a preparation gate before inference.

Private skill installation/status through the release binary succeeded for both
Runtimes: skill-set 3, binary compatibility 3, four equivalent skills and current
receipts. Install roots were scoped to private operator directories; global
owned_older files and vendor auth/config were not edited. Native loading and
natural initiation remain NOT_OBSERVED. The private operator recipe designates
Claude as initiator and Codex as inspector of the same Execution, contains public
discovery commands and supplies no copy-ready workflow-run command. It explicitly
refuses launch while prerequisites remain unresolved.

## Validation and preservation

- Initial fixture: `go test -count=1 ./...` and `go vet ./...` passed.
- Exact release source, independently archived into the private preparation:
  `go test -count=1 ./internal/stageexecution -run
  'TestExchange|TestRuntimeExchange|TestMessagePump'` passed (12.119s).
- Same source: `go test -count=1 ./cmd/lingo -run
  'TestPublicWorkflowRunSameRepository|TestPublicCompositionSameRepository|TestFreezeCommands'`
  passed (27.216s). These existing tests use synthetic runners and temporary
  state; none replaces an executable in the real qualification installation.
- Private final file/scope/test/vet checker correctly rejects the initial fixture
  because the contributions do not yet exist. This negative is not functional PASS.

Snapshots verify both historical clones' HEADs, refs, status, worktrees and R1
untracked label file digests are identical. All existing snapshotted payloads
remain byte-identical except the explicit Project installation/manifest and
Workflow revision index. The historical Execution, artifacts and Workflow bytes
remain unchanged; public list/status still shows only the previous completed
Execution `78004e9d-f6cb-4560-b050-af51b2c83e21`. No fixture remote exists to push;
no fixture remote mutation was performed. This is bounded observation, not a
universal OS/Provider audit.

The 47-row matrix is untouched: **2 PASS, 2 FAIL, 21 BLOCKED, 3 NOT_RUN,
19 UNVERIFIED**. Work Item, product and architecture contracts remain unchanged;
design remains NOT_APPLICABLE. No product source, credential, global installation,
security remediation, merge, release, deploy, acceptance or Linear write occurred.

## Handoff

The adjacent sanitized JSON binds identities, decisions, remaining work and hashes.
The full private manifest and artifacts are under the lab's `d4-prepare-01`;
fixtures, full instructions and raw observations are not published. This bundle
is frozen as a **blocked preparation**, not an executable readiness certificate.
Resolve both blockers and revalidate before READY_FOR_D4_EXECUTION. Do not start
D4 automatically. The final AWF-EVENT:v1 receipt is retained privately for Maestro,
with publication commit/remote/CI facts recorded after push to avoid circular hashes.
