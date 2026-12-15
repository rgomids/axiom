# AXM-12 — T12-UBUNTU-BATTERY-03-R1

**PARTIAL / NO-GO**, 2026-12-15, ubuntu-arm-01 Linux arm64.
Local configuration corrected; one real Execution completed with three successful
Attempts. Functional qualification remains partial: no authenticated messages or
local commits, and the reviewer identified a source-scope gap in the CLI outcome.
This is not MVP acceptance. Next gate: **REVIEW / RECONCILIATION**.

## Baseline and corrected preflight

Clean Evidence branch at entry `8799ba153faa918f71e879cb009c7f83fea8629f`,
matching remote; PR #407 open/Draft. Main/tag v0.25.0 source:
`089f0f9159af9200d56a83d9eeab7ab42e188995`. The private installed binary and
verified installed documentation match that release; binary SHA256:
`19eb8a14e452937c212d1940152128cf0b9342dd7c6a13ead6d3d3bb1f23c4c4`.
UID 1002 owns the lab and existing executables. Every Axiom configuration
operation explicitly used the lab's absolute `state` and `projects` roots.
No global installation, vendor configuration, credential, product code or
Workflow change occurred.

The original [battery 03](evidence-axm-12-t12-ubuntu-battery-03.md) and its receipt
remain unchanged. All 166 historical checksum entries verified. Both clones'
20 compared surfaces matched that attempt's postflight before this run; no fetch
changed local refs. Public Execution lists were empty. Tracker read observed one
current dispatch; process observations found only this executor, not another
managed run. These observations are not a distributed dispatch lock.

The previous omission was corrected by requiring enabled bindings, explicit
invocation sources, existing executable identities, subscription diagnostics,
structural Project readiness, immutable Workflow and zero prior consumption
**before** calling `workflow run`. The earlier `runtime_not_configured` refusal
is configuration evidence, not a newly demonstrated product defect.

## Phase A — zero managed inference

The installed CLI does not provide `runtime list`; its help lists per-Runtime
status/auth plus binding/profile operations. Both binding/profile lists initially
reported `fresh`, revision 0, no configured entities. Candidate validation is
read-only and explicitly does not evaluate vendor model/effort support or login.
Both binding candidates returned `candidate_valid` without inference.

| Operation | Before → after revision | Preview digest |
| --- | --- | --- |
| Create Claude binding, enabled | 0 → 1 | `3370f8a39b1d8b6ab6b9a74453b4ee425112355367cb1f832719924eb545a300` |
| Create Codex binding, enabled | 1 → 2 | `3d4337a1e2a210cdbea2cc152d4f0532f4ef7affb17c34ddb1745131026d8028` |

Each apply used its own exact preview digest and freshly observed expected
revision, with `--authorize-local`, followed immediately by public read-back.
Creation already enables the binding; a redundant enable mutation was omitted.
The interface exposes exact local authority, with no non-delegable human approval
flag/gate for these operations. The dispatch authorized these local mutations;
no human decision was fabricated. Full sanitized previews, candidate digests,
commands, exit codes and revisions are in the adjacent JSON.

Supported reversal is `runtime binding disable --runtime <id>` preview, followed
by that exact candidate with its returned revision/digest and local authority.
It was not executed; no internal store edit or file-copy restoration occurred.

Resolved existing installations:

- Claude: `/home/grokbot/.local/bin/claude` resolves to the existing 2.1.312
  installation; owner grokbot, mode 755; subscription method `claude.ai` observed.
- Codex: `/home/grokbot/.local/bin/codex` resolves to the existing 0.165.0
  aarch64 standalone installation; owner grokbot, mode 700; method `chatgpt` observed.

Bindings and Profiles are distinct. Installed documentation and ADR-0037 permit
explicit Workflow fields and per-agent overrides without named Profiles. No
Profiles or defaults were created. The Project schema-4 manifest has no separate
Runtime policy restriction; the agents explicitly allow Claude/Codex as recorded.
Model/effort sources are Claude `claude-haiku-5-5` / low from the Workflow and
Codex `gpt-6.1-sol` / low via the authorized model overrides plus Workflow effort.
No Luna invocation occurred.

Readiness passed: bindings enabled, executables present, both subscription
logins revalidated without inference, Project structurally ready, clones intact,
zero Executions/Attempts/processes and grant 0/3, 0/900. Runtime authoring still
reports integration `unobserved`, authentication `unknown` and model/effort support
`unconfirmed`; these are distinct from the scoped login observations and later
real Attempts. Global skill compatibility remains the pre-existing
`owned_older`/legacy diagnostic. No global repair or native initiation claim.
`stage diagnose` requires an existing Execution; it was not used as an invented
prelaunch dry-run. **Phase A managed processes/seconds: 0 / 0.**

## Phase B — one Execution, no replay

Execution: `78004e9d-f6cb-4560-b050-af51b2c83e21`, terminal `completed`, revision 14;
one run call, exit 0. Selected Workflow `ubuntu-t12` r1 definition digest remains
`80b733ae0281f99c4b5f6714db078952580242dbd7fd6b05e623adb86f550df8`.
Its compiled Execution workflow digest is separately
`sha256:5ee831caea5e7063aa73e92e4fda333f530fef34efb2f3fdbac6aec360975caf`;
these identify different representations and are not substituted.

The recovered proposed command retained every argument, including the read-only
reviewer instructions, used the verified release binary, and added only:
`--select build/cli.model=gpt-6.1-sol` and
`--select build/reviewer.model=gpt-6.1-sol`.

| Agent | Attempt | Runtime/model | UTC start → end | Seconds | Exit |
| --- | --- | --- | --- | ---: | ---: |
| library | `9314663e-87dc-414d-a1d5-12e20fe83dda` | Claude / claude-haiku-5-5 | 14:44:19.406470477 → 14:44:45.778837694 | 26.372367 | 0 |
| cli | `af541cca-5de5-425e-a776-303e8e1b194b` | Codex / gpt-6.1-sol | 14:44:19.180574497 → 14:45:27.613979522 | 68.433405 | 0 |
| reviewer | `d148f046-465b-4430-b06e-d013bd67cc2a` | Codex / gpt-6.1-sol | 14:45:29.567333424 → 14:46:23.523845170 | 53.956512 | 0 |

All effort low, Attempt number 1, timeout 300s, maximumAttempts 1. Peak recorded
concurrency 2; reviewer began after both predecessors ended. Aggregate canonical
process intervals: **148.762284s**; CLI wall duration: 128.748680s. These are
recorded process intervals, not CPU time or a billing measurement. Prior grant
consumption was zero; cumulative consumption is one Execution, three processes,
three Attempts. No processes or new Executions remain authorized; 751.237716
unused seconds grant no additional process. No retry, fallback, probe or subagent
was observed. No managed PID remained at the postflight process check.

Three attempt-correlated artifacts were retained and their byte digests verified.
Both writers added `label.go` and `label_test.go`, left untracked, without commits.
Executor postflight `go test -count=1 ./...` and `go vet ./...` passed in both
repositories. The reviewer also reported independent test/vet passes and exact
addition diffs; writer command histories are not independently proven by that.

The reviewer found no formatter defect, but identified that the CLI writer
implemented the library-linked Work Item in the CLI Repository. It followed the
assigned binding and disclosed the discrepancy. Reconcile this fixture/source
scope before delivery; no product defect or unauthorized target change is
inferred. Zero Execution-owned messages were recorded, so authenticated
cross-vendor question/answer remains unproven. There was no same-Repository
integration or local-commit proof. Exit 0 and technical completion do not satisfy
these missing functional obligations. No correction or second run was attempted.

## Postflight, qualification and limits

Public bindings/Profiles still show revision 2, both enabled, no Profiles.
Project selection, Workflow definition/revision/digest are unchanged. There is
exactly one new completed Execution. All 18 non-status clone comparisons are
identical, including HEADs, refs, remotes, remote refs, PRs, available repository
events, worktrees and tracked-file/index inventory. Both status comparisons show
the two authorized local additions; their hashes and exact private addition
diffs supplement `git ls-files --stage`, which excludes untracked files.

No E2E remote effect was observed. Reviewer reports no repository writes; its
retained exact diffs agree with the writers' outcomes. There is no continuous
OS write audit, so this is not universal proof that no transient write occurred.
Equal snapshots cannot exclude unexposed/transient Provider writes, and the
recent-events API is not a complete audit log. Unrestricted launcher permissions
accepted in ADR-0039 were preserved; read-only labels are not OS isolation.

The 47-row matrix remains **2 PASS, 2 FAIL, 21 BLOCKED, 3 NOT_RUN, 19 UNVERIFIED**.
Only incremental properties are updated for T02/T05/T06/T09/T12; no whole
criterion is promoted without all original obligations. Missing bindings/login
are resolved locally; collaboration, integration, native initiation, T11,
T14/P-AC7, T15, Q6/V9, security remediation, remote delivery and human acceptance
remain independently pending. D4's five-process proposal remains NOT_AUTHORIZED.
The NO-GO of 11/11 remains in force.

## Evidence handoff

The adjacent JSON includes the complete structured receipt, mutation audit,
47-row matrix and snapshot digests. The checksum manifest binds public documents
and selected private observations. Raw vendor/provider bodies and result
transcripts remain private. No product contract or ADR was changed.

Only sanitized Evidence is committed and pushed without force to the existing
branch/PR #407, which remains Draft. Commit/remote/CI observations are finalized
in the separate AWF-EVENT:v1 handoff receipt to avoid self-referential hashes.
No Linear publication is authorized (`linear_published: false`); Maestro publishes.
No notification, merge, release, deploy, acceptance or closure is performed.
