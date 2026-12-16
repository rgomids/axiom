# AXM-12 — MVP-FINAL-E2E-02

Incremental qualification on **2026-12-15, Ubuntu Linux arm64**.
**PARTIAL / NO-GO**. Human acceptance remains pending.
No product code, contract, Workflow revision or security remediation changed.
The [attempt 01 Evidence](evidence-axm-12-mvp-final-e2e-01.md) remains historical.

## Baseline and authority

Published v0.25.0, its lightweight tag, `origin/main` and release target all
resolve to `089f0f9159af9200d56a83d9eeab7ab42e188995`. Entry branch:
`docs/axm-12-mvp-final-e2e`, HEAD
`b9f51bf0746a264457cc898f7a9a4633865bb634`, clean, matching the remote.
[PR #407](https://github.com/rgomids/axiom/pull/407) was read back open/Draft.
This branch adds Evidence to the same source; it is not a new product candidate.
No source PASS is transferred to unrelated code or a future remediation.

Host `ubuntu-arm-01`, Linux aarch64, grokbot UID 1002; workspace and worktree
parent owned by grokbot, mode 0700; approximately 155 GiB available.
Existing worktrees/WIP were inventoried and preserved. Recent AXM-12 events
contained the [attempt 02 prompt](https://linear.app/rgomids/issue/AXM-12#comment-416e6803)
and attempt 01 completion; no other attempt 02 execution/completion was observed.
The only observed Codex maintainer process was this executor, with actual argv
`codex exec -m gpt-6.1-sol --sandbox danger-full-access ...`.
No new dispatch was sent. Older paginated journal history is not asserted to
be a global execution lock; the local process and canonical Execution reads
are complementary bounded observations.

All 23 private files in the previous checksum manifest and its published JSON
hash revalidated without mismatch. Installed release binary hash remains
`19eb8a14e452937c212d1940152128cf0b9342dd7c6a13ead6d3d3bb1f23c4c4`.
Public `version`, Project show, exact Workflow show, docs inspect and Execution
list returned exit 0. The list remained empty; r1/digest and release identity
were preserved. Both fixture repos were clean; HEAD/local refs/remote refs
matched attempt 01 snapshots for all eight compared surfaces. No product
remote write occurred. This does not audit transient writes or all Provider events.

Read contracts: AGENTS, CONTRIBUTING, SECURITY, Constitution, Specs 007/015,
[Plan 015](plan.md), [Tasks 015](tasks.md), Spec 010 reconciled contract/Q6/Plan V9,
ADR-0037 and accepted ADR-0039; #278, #15, AXM-1/AXM-42, runbook and grants.
Historical Proposed language and proposed ADRs grant no new authority.
Design remains NOT_APPLICABLE for this backend slice.

## Toolchain and independent checks

System Go is **1.27.3**; go.mod, CI `go-version-file` and the documented local
reproduction use **1.26.0**. The exact 1.26.0 toolchain was already cached.
Codex CLI 0.165.0, Claude Code 2.1.312, Git 2.43.0 were observed.
Codex login reports ChatGPT; actual executor model is explicitly Sol.
Local current-session quota telemetry showed 10% of the five-hour window and
12% weekly used when inspected; these are observations, not future capacity.
Claude `auth status` reports loggedIn=false. No API key/fallback was used.

Staticcheck's official script pins v0.8.1 / 2026.2.1 and selected correctness
checks including tests. The existing analyzer was built with Go 1.27.3;
its version remains the required pin. Reproduction uses Go 1.26.0 on PATH
and unsets inherited `GOROOT` **only in that subprocess**. The first private
attempt changed PATH alone and failed because inherited GOROOT still pointed
at 1.27.3: compiler version mismatch, not a product diagnostic. Correcting
that environment yielded PASS. No policy update, suppression, go.mod change
or analyzer upgrade was needed. See the [local quality policy](../../development/go-quality.md)
and [Staticcheck CLI documentation](https://staticcheck.dev/docs/running-staticcheck/cli/).

The [Go race documentation](https://go.dev/doc/articles/race_detector)
requires CGO and a C compiler and lists linux/arm64 support. No compiler or C
headers were initially available. Ubuntu packages were downloaded using the
existing APT indexes, integrity-checked by APT and extracted with `dpkg-deb -x`
under the private lab; no package scripts, sudo, global installation or new
infrastructure were used. GCC 13.3.0 (`13.3.0-6ubuntu2~24.04.2`), binutils
2.42, libc development headers and compiler dependencies are process-local.
A private wrapper supplies the sysroot and tool paths; private loader/library
links reference the already-installed host libc. A first C probe refused
missing unprefixed `ld`; adding private `ld`/`as` aliases fixed the tool fixture.
The successful C probe precedes `CGO_ENABLED=1 go test -race -count=1 ./...`.
No race exclusions or weakened tests were added.

Gitleaks **8.30.0** was obtained privately from its
[official release](https://github.com/gitleaks/gitleaks/releases/tag/v8.30.0),
archive SHA checked against the published checksum before extracting only the
regular executable member. `gitleaks detect --source . --no-git --redact`
returned exit 0 with an empty JSON finding list. This is a working-tree secret
scan, not historical Git scanning, vulnerability clearance or embargo resolution.

The adjacent [JSON](evidence-axm-12-mvp-final-e2e-02.json) contains commands,
exit codes, durations, toolchain/configuration and exact-source attribution.
The [checksum manifest](evidence-axm-12-mvp-final-e2e-02-checksums.json) binds
public artifacts and selected private logs/receipts; raw auth/Provider data,
Runtime transcripts and private security material are excluded.

## T14 / P-AC7 diagnosis and decision

[The full incremental inventory](evidence-axm-12-mvp-final-e2e-02-simplification.json)
lists every added/removed production path, Go path change/rename, and the first
commit/line count for each post-S3.4 addition. Reproduction uses
`git ls-tree -r --name-only <sha>`, every `.go` except `_test.go` throughout the
tree, consistently including build-tag files and testdata. This matches the
previous methodology and S3.4's independent whole-repository cross-check.
Physical lines include comments/blanks; exported declarations use Plan regexes,
not semantic API reachability. Exit 0 means measurement succeeded, not criterion PASS.

| Revision | Production paths | Physical lines | Exported types | Exported funcs/methods |
| --- | ---: | ---: | ---: | ---: |
| Approved baseline `0a65d9a` | 334 | 73,707 | 858 | 1,094 |
| Historical measured S3.4 `cfa39d3` | 309 | 63,053 | 721 | 886 |
| v0.25.0 source `089f0f9` | 328 | 66,064 | 730 | 929 |
| Current minus baseline | −6 | −7,643 | −128 | −165 |

The original S3.4 reduction was −25 files; later changes added 19 without
removing a production path. Across the complete interval: 49 paths added,
55 removed; rename-aware diff is included to expose movement. Line/type minima
still pass numerically; the required −15 files fails by nine. Four of the 19
are historical reader/writer/concurrency fixtures in testdata whose names do
not end `_test.go`. Excluding them only now changes the criterion and still
leaves 324 versus the required maximum 319. No such reclassification was used.

The additions implement bounded launch diagnosis/accounting (seven files,
including two fixtures), repository integration/workspace (two), capture/recovery
(two), object-birth identity (two platform files), ancestor/UID diagnostics
(four), and concurrency compatibility fixtures (two). They accompany reviewed
#370/#376/#392/#396/#399/#405 changes. Net growth is therefore traceable to
functional/recovery work after the historical deletion proof; it is not an
unexplained failed deletion count or a proven product bug.

Plan A–L still supplies legitimate review targets: retained inert historical
recognition/retention consumers, duplicated launch/accounting representations,
and the common integration/capture boundary. Each removal would first require
caller/import and invariant evidence, including old-state recognition, Linux/
Darwin identity, recovery and no-replay. Tiny platform files are required by
build selection; concatenating them or unrelated domain/adapter files merely
to remove nine paths is not a demonstrated simplification. No specific nine-file
removal has yet passed the Plan's survival-proof comparison. There is no
validated low-risk local correction to make unilaterally.

Decision for Rafael (T14/P-AC7 stays **FAIL** until formal disposition):

- **A — Keep target and authorize bounded additional simplification.** Start
  with one inventory/caller-analysis task against Plan A–L, then only justified
  removals and focused regressions. Estimate: medium/high effort and regression
  risk across persistence/process/integration boundaries; a reliable coding-time
  estimate needs that analysis. No promise that nine safe deletions exist.
- **B — Formally revise the criterion.** Lowest implementation cost, but changes
  approved acceptance and requires an explicit product/architecture rationale
  and contract reconciliation. Existing LOC/type savings alone cannot waive it.
- **C — Formally defer structural simplification.** Isolates an acceptance-policy
  decision from unrelated proven functional/recovery fixes, but leaves explicit
  debt and requires an approved MVP scope change and owner/follow-up criteria.

**Recommendation: C for human evaluation**, because the historical structural
replacement met its original numerical proof and later correctness/integration
work explains the erosion. Preserve the debt and current FAIL; do not execute
C or infer waiver. If the target remains a hard MVP requirement, choose A with
an analysis-first scope. Removal becomes harder to change safely once it touches
persisted formats and compatibility; B/C make the acceptance policy the durable
choice. None resolves other NO-GO gates.

## Remaining proof preparation

Reuse existing deterministic fixtures rather than add a parallel harness:

| Gap | Existing fixture / observer | Remaining real proof and gate |
| --- | --- | --- |
| Same-repo integration | `TestPublicWorkflowRunSameRepositoryIntegration`, conflict/failed-check siblings; isolated temporary Git repos and fake vendor | Two real writers plus dependent read-only reviewer; final integration ancestry/checks; no remote writes |
| Frozen r1/r2 + restart | `TestI404StoreFrozenWorkflowProgressRestartAndCAS`; immutable snapshot, stale CAS and reload assertions | Pending real r1, publish/select r2 through public interfaces, later new run and restart read-back; preserve existing r1 |
| Recovery/no replay | `TestPublicWorkflowRunRunnerFenceAndUnknownEffectsNeverReplay`, capture crash/fence tests | Safe real refusal/cancel/unknown observation under an explicit process envelope; no historical Execution reactivation |
| Human review/rework | `TestPublicRejectedResultAndLinkedReworkUseCanonicalLifecycle` and retained-note tests | Rafael's actual T11 decision first; linked new Execution receives no inherited authority |
| Delivery | `TestPublicExecutionDeliveryExactGrantAndChildDenial`, lost-response/denied-effects tests | New exact result-bound delivery packet and grant; inspect-before-retry; never attach old PRs to new Executions |
| Native initiation | Installed public skills/help/readiness surfaces | Fresh native Codex and Claude operator sessions; managed writer processes are not native operator proof |
| Q6/V9 | Historical V8 OS controls and installed corpus hashes retained | Transport-aware observer controls, independent A/B, same-label/mismatch/absent/tampered sessions per Runtime; no weakened matrix |

These fixtures are included in the full deterministic suite. They are synthetic
and cannot promote the corresponding real criterion. No new Workflow/store edits
were made. Existing fixtures remain README-only; no fake generated outcome was
inserted. Preparing extra unneeded scripts would duplicate existing coverage.

Battery 03 remains **BLOCKED_BEFORE_LAUNCH** with zero new Executions, zero vendor
processes and zero process-seconds. Preserve its existing three-process/900-second
allowance, Sol overrides, Claude Haiku, low effort, attempts=1, concurrency≤2,
read-only dependent reviewer, no retry/fallback/subagents/API keys. It was not
partially launched. The engineering executor is separate from managed Runtimes.
ADR-0039 process permissions are preserved; no vendor sandbox precondition was
introduced. Q6's distinct source-access proof still needs effective OS controls.

## Grouped human dependencies and inference proposal

1. Restore Claude subscription login locally; no password/token requested.
2. Authorize the private remediation target through the existing private channel.
   A generic request is prepared only in the private lab and was not transmitted;
   no private target/fork/infrastructure was created. Public receipt contains no
   identifiers, affected paths, PoC, patch or exploitable details. The private
   gate remains unresolved regardless of CI/scanner results.
3. Decide T14/P-AC7 A/B/C above; no unilateral criterion change.
4. Review the **next bounded inference grant**, separately from battery 03.
5. Review T11 Execution `d96fa903-a44e-4dc2-a5a5-a956a6c7d80d`; no executor disposition.
6. Authorize eventual exact delivery and separately decide backend acceptance.

**Proposed next grant, NOT AUTHORIZED:** after battery 03 results and Claude login,
at most **five processes / 1,500 aggregate seconds**, 300 seconds each, low effort,
attempts=1, concurrency≤2, no retries/fallback/subagents/API keys, Ubuntu only.
Two native operator processes (one `claude-haiku-5-5`, one `gpt-6.1-sol`) exercise installed
conversational initiation; only the designated initiating operator may start
one new same-repo Execution containing exactly three managed processes (`claude-haiku-5-5`
writer, `gpt-6.1-sol` writer, dependent `gpt-6.1-sol` read-only reviewer). The second operator
inspects/resumes without new managed launches; no remote product effects.
The five-process cap includes both operators and all three managed processes;
the parent must budget its 300 seconds including any synchronous child wait.
If this cannot fit, stop and report PARTIAL; never silently extend the deadline.
No process may recurse into a second workflow or consume a second grant.

This combines native initiation and same-repo proof while retaining independent
operator identities; it cannot establish Q6 or T11 rework. Unlike an upfront
23-process request, it limits the next decision to observable operational gaps.
There is **no new full-acceptance total grant**. Q6 still needs the sixteen
separate planned native scenarios (eight per Runtime) unless a later reviewed
recipe proves equivalent coverage; up to two rework processes remain conditional
on actual human rejection/rework. Their old 4,800/600-second estimates are
planning bounds only, not grants, and should be requested only after controls/
lineage are ready. Deterministic r1/r2/readiness/delivery-packet preparation
itself consumes no inference; any new real attempt must be counted in an exact
future envelope. Do not automatically sum existing/historical allowances.

An actionable delivery grant cannot yet exist. Required fields: new Execution
and result identity, repository key and exact remote, source/base/head/branch,
patch/tree/request digests, allowed push/PR effects and metadata, deduplication
query/read-back and unknown-effect disposition. They remain absent until actual
results; no invented placeholders are executable authority.

## Review and handoff

The executor self-check uses Ponytail review and Axiom review/documentation
reconciliation. It is not independent engineering approval. No new functional
defect was demonstrated; no product patch, corrective PR or candidate is claimed.
Attempt 01 recorded one qualification cycle; this is a second qualification,
zero product correction cycles here, at most three of the original five remain.
This count grants no extra inference. No optional requirement was introduced:
`deferred_findings=[]`, `fixed_defects=[]`.

Complete receipt is prepared after commit/non-forced push, exact remote SHA
verification and CI observation. No tracker-write authorization appears in the
effective dispatch: `linear_published=false`; no duplicate event or Cursor
notification is sent. Next gate: **independent engineering review and
reconciliation**, checkpoint **AWAITING_EXECUTION_REPORT**, with explicit human
dependencies. No merge, release, deploy, closure or acceptance is performed.

## Consolidated criterion matrix

All 47 statuses retain their exact-source scope. The JSON row for each ID records
contract/revision, previous/current state, nature, SHA, command/exit or explicit
absence, Evidence, limitation, blocker and next action. No row was promoted by
Staticcheck, race or CI alone. T03 and V8 retain their previously verified exact
artifact observations; neither is a new real Runtime test.

| Criterion | Previous | Current | Evidence nature |
| --- | --- | --- | --- |
| T01 | UNVERIFIED | UNVERIFIED | real installed + historical |
| T02 | BLOCKED | BLOCKED | real diagnostic |
| T03 | PASS | PASS | real installed + Provider read |
| T04 | NOT_RUN | NOT_RUN | historical only |
| T05 | BLOCKED | BLOCKED | real configuration; no inference |
| T06 | BLOCKED | BLOCKED | real configuration; no inference |
| T07 | UNVERIFIED | UNVERIFIED | synthetic + historical |
| T08 | NOT_RUN | NOT_RUN | historical only |
| T09 | UNVERIFIED | UNVERIFIED | real reads + synthetic checks |
| T10 | UNVERIFIED | UNVERIFIED | real refusal + synthetic checks |
| T11 | BLOCKED | BLOCKED | historical human gate |
| T12 | BLOCKED | BLOCKED | real snapshots; no delivery |
| T13 | BLOCKED | BLOCKED | synthetic + real negatives |
| T14 | FAIL | FAIL | deterministic source measurement |
| T15 | BLOCKED | BLOCKED | Evidence/human gate |
| P-AC1 | UNVERIFIED | UNVERIFIED | real configuration + synthetic |
| P-AC2 | NOT_RUN | NOT_RUN | historical + synthetic |
| P-AC3 | BLOCKED | BLOCKED | synthetic + historical |
| P-AC4 | BLOCKED | BLOCKED | real configuration |
| P-AC5 | BLOCKED | BLOCKED | synthetic + real negatives |
| P-AC6 | BLOCKED | BLOCKED | historical + human/effect gates |
| P-AC7 | FAIL | FAIL | deterministic source measurement |
| R-1 | UNVERIFIED | UNVERIFIED | deterministic + CI |
| R-2 | BLOCKED | BLOCKED | native conversational proof absent |
| R-3 | BLOCKED | BLOCKED | human acceptance absent |
| K1 | UNVERIFIED | UNVERIFIED | real installation + CI |
| K2 | UNVERIFIED | UNVERIFIED | real installed reads |
| K3 | UNVERIFIED | UNVERIFIED | real installed configuration |
| K4 | UNVERIFIED | UNVERIFIED | real definition + synthetic |
| K5 | UNVERIFIED | UNVERIFIED | synthetic + historical |
| K6 | BLOCKED | BLOCKED | real Work Item read |
| K7 | BLOCKED | BLOCKED | real auth diagnostic |
| K8 | BLOCKED | BLOCKED | synthetic + historical |
| K9 | UNVERIFIED | UNVERIFIED | real help/JSON/man |
| K10 | BLOCKED | BLOCKED | no new delivery |
| K11 | BLOCKED | BLOCKED | human gate |
| K12 | BLOCKED | BLOCKED | aggregate |
| Q6 | BLOCKED | BLOCKED | real OS controls; no native Runtime proof |
| V1 | UNVERIFIED | UNVERIFIED | synthetic + installed reads |
| V2 | UNVERIFIED | UNVERIFIED | synthetic + installed reads |
| V3 | UNVERIFIED | UNVERIFIED | real install/reinstall + synthetic |
| V4 | UNVERIFIED | UNVERIFIED | synthetic |
| V5 | UNVERIFIED | UNVERIFIED | synthetic + CI |
| V6 | UNVERIFIED | UNVERIFIED | synthetic + artifact validation |
| V7 | UNVERIFIED | UNVERIFIED | real man reader |
| V8 | PASS | PASS | real OS-observed, no Runtime |
| V9 | BLOCKED | BLOCKED | native Runtime proof absent |

Totals: 2 PASS, 2 FAIL, 21 BLOCKED, 3 NOT_RUN, 19 UNVERIFIED.

## CI provenance

The [exact-source Release artifacts run](https://github.com/rgomids/axiom/actions/runs/47232110240)
was read back success, including Linux/macOS native suites, contracts, macOS
smoke, Linux arm64 native acceptance and both upgrade journeys. The
[publish run](https://github.com/rgomids/axiom/actions/runs/49313043870) was also
observed success for the requested source filter. This is existing release CI,
not a fresh local race result or a new product acceptance. Prior monitoring
failure and the private gate are not cleared by these observations. New Evidence
HEAD CI is recorded separately in the post-push completion receipt.

## Local suite timing and retained failures

`go test -count=1 ./...` returned **exit 1** after 973.776 seconds. Its only
failing package was `cmd/lingo`, which reached the default whole-package
10-minute timeout (600.197 seconds) during
`TestHierarchicalHelpBlackboxPrecedesComposition`. All other package results
were successful or reported no tests. No assertion failure was recorded.
Concurrent builds/instrumented work and cold canonical-toolchain caches are
possible timing contributors, not a demonstrated product cause.

Only `go test -count=1 -timeout=20m ./cmd/lingo` was repeated: **exit 0**, 514.030
seconds wall time (package time 509.791 seconds). The larger budget follows
native Linux qualification's existing 20-minute package timeout. It changes
only this local invocation; no test, assertion, check policy or Go source changed.
The original complete command remains FAIL; the complete package set has
successful local non-race coverage across the original run and this scoped run.
The distinction is retained in the machine-readable receipts, not hidden by a
new aggregate PASS for the original command.

The initial full race command returned **exit 1** after 1,402.302 seconds.
Its only failing package hit CLI's default package timeout, during
`TestPublicWorkflowAgentInvocationPrecedence` (601.064 seconds). That failure
is distinct from the former missing-compiler blocker and is preserved. The
scoped instrumented recheck uses the same private compiler/CGO configuration
and the existing native Linux 20-minute budget; its final receipt records the
actual outcome. Neither timeout established a product assertion failure or a
data-race diagnosis. No CI result replaces either local execution.


The scoped race recheck completed **exit 0**, **402.694 seconds** wall time,
with Go 1.26.0, linux/arm64, `CGO_ENABLED=1`, the same private GCC 13.3.0 wrapper,
and `go test -race -count=1 -timeout=20m ./cmd/lingo`. No race diagnostic was
observed. An exact `go list ./...` set comparison confirms every package is
covered by successful/no-test original results plus the single CLI recheck,
separately for instrumented and non-instrumented runs. This is local partitioned
coverage, not a passing exit for either original complete command, universal
race absence, CI substitution or functional MVP acceptance.

| Check | Exit | Outcome / scope |
| --- | ---: | --- |
| `go test -count=1 ./...` | 1 | CLI package timeout; 973.776s total; all other packages successful/no tests |
| `go test -count=1 -timeout=20m ./cmd/lingo` | 0 | PASS; 514.030s; restores complete non-race package coverage |
| `CGO_ENABLED=1 go test -race -count=1 ./...` | 1 | CLI package timeout; 1402.302s total; all other packages successful/no tests |
| `CGO_ENABLED=1 go test -race -count=1 -timeout=20m ./cmd/lingo` | 0 | PASS; 402.694s; restores complete instrumented package coverage |
| `go vet ./...` | 0 | PASS; 36.505s |
| `go build ./...` | 0 | PASS; 7.323s |
| `go mod verify` | 0 | PASS; 6.188s |
| Official format / tidy / quality regression contracts | 0 each | PASS; exact commands/durations in JSON |
| Official Staticcheck v0.8.1 on Go 1.26.0 | 0 | PASS; approximately 293.440s |
| Gitleaks 8.30.0 working-tree secret scan | 0 | PASS; 41.709s; final precommit hygiene separately bound by completion receipt |
| Repository validator | 0 | PASS; approximately 343.731s |
| Offline documentation test | 0 | Bounded checks pass; approximately 220.558s; overall native qualification remains PARTIAL |

Final Claude auth diagnostic still returned exit 1 / not logged in, with no API
provider overrides present. Battery 03 remains before launch. No product fix was
needed to address either toolchain issue; no new functional defect was proved.
