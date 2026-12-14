# AXM-12 — MVP-FINAL-E2E-01

Qualification of published **v0.25.0**, source
`089f0f9159af9200d56a83d9eeab7ab42e188995`, on 2026-12-14.
**PARTIAL / NO-GO** for backend acceptance. This is Evidence, not product
acceptance, a release candidate, or a change to an accepted contract.

## Authority and ownership

The operator's MVP-FINAL-E2E-01 instruction authorizes deterministic qualification,
bounded proven-defect corrections, development commits/non-forced push/PRs and
this sanitized Evidence. The [existing dispatch](https://linear.app/rgomids/issue/AXM-12#comment-5348df6f)
was already accepted; it was not repeated. Available AXM-12 journal pages were
reconciled before publication. No earlier completion for this attempt was found.

Contracts read at the source above: AGENTS, CONTRIBUTING, Constitution,
[Spec 007](../007-configurable-workflows/spec.md), its
[#404 concurrency amendment](../007-configurable-workflows/amendment-404-canonical-stage-concurrency.md),
[Spec 015](spec.md), [Plan 015](plan.md),
[ADR-0037](../../decisions/0037-one-canonical-execution-for-new-runs.md),
[ADR-0039](../../decisions/0039-unrestricted-runtime-stage-processes.md),
the [runbook](https://linear.app/rgomids/issue/AXM-1#comment-88f42a8d),
[#278](https://github.com/rgomids/axiom/issues/278),
[#15 K1–K12](https://github.com/rgomids/axiom/issues/15), AXM-42 and
[historical Evidence](evidence-axm-12-e2e-v0242.md).
Spec 015's dated Proposed text does not undo ADR-0037's accepted supersession;
ADR-0039's 2026-11-18 acceptance and bounded amendments are effective. Design:
NOT_APPLICABLE (CLI/backend). No frontend, dashboard, API or contract change.

## Preflight and published artifact

- Host `ubuntu-arm-01`, user `grokbot`, Linux aarch64; Go 1.27.3.
  Workspace started clean/detached at the release source. Remote main and tag
  both matched that exact source; origin is `https://github.com/rgomids/axiom.git`.
  About 155 GiB free at preflight. No other Axiom/Claude execution process was
  observed; the active Codex maintainer process was this executor.
- Lab: `/home/grokbot/axiom-e2e/axm-12/ubuntu-20261121-t12`, owner grokbot,
  private state/projects roots explicitly passed through `LINGO_STATE_ROOT` and
  `LINGO_PROJECTS_ROOT`. Historical Evidence, fixtures and old binaries retained.
- Supported installer: `sh scripts/install.sh --version v0.25.0 --bin-dir
  <lab>/install-v0250/bin --receipt-dir <lab>/install-v0250/receipts`.
  New private destination; no global installation or skill overwrite.
  Reinstall returned `install_status=unchanged`.
- Release archive SHA-256:
  `f3c09e0d8bec4957bef86eab164e23de0872e26e17fe5cce8439bd51ddda4726`.
  Linux arm64 verifier SHA-256:
  `0f73a230ad899c4c5543c0a64646b36a9ff4e0b97baeb83a0b79c3cea621ccb7`.
  Published SHA256SUMS downloaded and compared before local verifier execution.
- Installed binary SHA-256:
  `19eb8a14e452937c212d1940152128cf0b9342dd7c6a13ead6d3d3bb1f23c4c4`;
  `version=0.25.0`, `revision=089f0f9159af`, `sourceState=clean`.
  `docs inspect` verified the bound installed generation, 29 files and
  sourceCommit equal to the release source. Global Codex/Claude skills were
  reported `files=mismatch`, `loaded=unknown`; they were preserved.
- Project `470991da-081b-467d-ad97-ad32f9a3a463`, slug `axm12-ubuntu-t12`;
  selected `ubuntu-t12` r1, digest
  `80b733ae0281f99c4b5f6714db078952580242dbd7fd6b05e623adb86f550df8`.
  Public show/validate confirmed identity, two available bindings and
  `structure=valid`, `effective=ready`; authentication/inference explicitly not
  evaluated by Project validation. Definition copied to a scratch file from
  public output, then validated without modifying the immutable revision.
- Library origin `rgomids/axiom-e2e-library`, HEAD
  `258ce164e705d8ab4291d0658245f63cb6bfdf43`; cli origin
  `rgomids/axiom-e2e-cli`, HEAD
  `012fd98edcb47d1af5936431bec17680ef3e54b5`. Both initially clean.
  Existing Issue #1 links were read through installed Axiom and the Provider;
  no duplicate Work Item or Provider write.

## Battery 03 and real blockers

The [original grant](https://linear.app/rgomids/issue/AXM-12#comment-ea3a7148),
[ADR-0039 renewal](https://linear.app/rgomids/issue/AXM-12#comment-39f9b905),
[battery 02 receipt](https://linear.app/rgomids/issue/AXM-12#comment-96dd1223)
and [post-fix decision](https://linear.app/rgomids/issue/AXM-12#comment-37c43e50)
were read. Batteries 01/02 consumed zero processes. #405 removes the mapper
blocker; it does not prove real T12.

Battery 03: **BLOCKED before launch**, zero new Executions, zero Runtime inference
processes, zero process-seconds consumed in this attempt. Public Runtime auth
observed Codex subscription login, but Claude `unavailable/not_logged_in`,
`method=none`. Versions: codex-cli 0.165.0; Claude Code 2.1.312. No relevant
API override environment variables were present. No API key, alternative model,
fallback, probe inference, retry or subagent was used. Restoring subscription
login is an operator action; the agent did not modify credentials.

The unconsumed grant is one new Execution, maximum three processes: library
`claude --model claude-haiku-5-5`; cli and dependent read-only reviewer
`codex -m gpt-6.1-sol`; effort low, maximumAttempts=1, 300 seconds each,
900 aggregate process-seconds, concurrency at most two. Workflow r1 still
declares Luna; the authorized Sol replacement must be supplied as explicit
`build/cli.model` and `build/reviewer.model` overrides and frozen on a real run.
Reviewer instructions must be overridden read-only as in battery 02. These
are planned selections, not observed attempts/resolution. No Execution ID,
WorkflowBinding or attempt duration is invented.

ADR-0039 is respected: no vendor sandbox is imposed on Stage launches. Read-only
instructions, cwd and worktrees are not host confinement. No remote fixture
push/branch/PR was performed. Historical PRs #2/#3 and Execution `2b269dfb` do
not belong to a new Execution. Snapshots cannot exclude transient writes.

## Single criterion matrix

`UNVERIFIED` means the complete criterion lacks current operational proof;
the last column retains narrower observations and historical Evidence.
All current rows bind to the published source/hash above; synthetic checks
and historical runs never substitute for required real Runtime behavior.

| Criterion | Status | Evidence nature | Observed scope / gap |
| --- | --- | --- | --- |
| T01 | UNVERIFIED | real installed + historical | Current Project/bindings valid/ready; new bootstrap creation retained from 5cd783bd history, not rerun. |
| T02 | BLOCKED | real diagnostic | Codex subscription observed; Claude not_logged_in. New effective attempt tuple/inference absent. |
| T03 | PASS | real installed + Provider read | Existing library#1 and cli#1 loaded through Axiom; GitHub read-back and hashes retained. No create-path claim. |
| T04 | NOT_RUN | historical only | Historical default-sdd results preserved; current default full outcome requires inference outside battery 03. |
| T05 | BLOCKED | real configuration; no inference | ubuntu-t12 r1 valid, DAG ceiling 2, library/cli roots then reviewer join. Real overlap/Q→A absent. |
| T06 | BLOCKED | real configuration; no inference | Two bound repositories; zero new Executions/outcomes, no inferred integration. |
| T07 | UNVERIFIED | synthetic + historical | Exact r1 unchanged; current r1/r2 pending-Execution/restart journey NOT_RUN. |
| T08 | NOT_RUN | historical only | No fresh authenticated native Codex and Claude conversational initiations in this attempt. |
| T09 | UNVERIFIED | real reads + synthetic checks | Installed help/status/docs/man and source checks observed; no new attempt artifacts/diffs. |
| T10 | UNVERIFIED | real refusal + synthetic checks | Two authority_required refusals with empty Execution lists; real fault/cancel/retry/abandon suite not run. |
| T11 | BLOCKED | historical human gate | d96fa903-a44e-4dc2-a5a5-a956a6c7d80d still requires actual human result decision; no approval inferred. |
| T12 | BLOCKED | real snapshots; no delivery | Battery 03 not launched; no new exact delivery request/authorization. Historical fixture PRs remain historical. |
| T13 | BLOCKED | synthetic + real negatives | Current deterministic safety coverage/release CI below; no claim of subprocess confinement or full operational qualification. Reproduced scanner findings require private security triage; no public vulnerability details. |
| T14 | FAIL | deterministic source measurement | 334→328 production .go paths, net −6 versus required −15. Historical FAIL not waived. |
| T15 | BLOCKED | Evidence/human gate | This packet recommends NO-GO; independent review and explicit MVP acceptance absent. |
| P-AC1 | UNVERIFIED | real configuration + synthetic | Current configuration/one-run interface; default real dispatch and full removal acceptance not established. |
| P-AC2 | NOT_RUN | historical + synthetic | No new real single-agent outcome or recovery; unit/fault checks do not substitute. |
| P-AC3 | BLOCKED | synthetic + historical | Current real cross-Runtime Q→A and same-repository integration not demonstrated; battery 03 alone would not prove same-repo integration. |
| P-AC4 | BLOCKED | real configuration | Two available repositories, no new Execution-scoped outcomes. |
| P-AC5 | BLOCKED | synthetic + real negatives | Current test/CI evidence is bounded; real cancellation/uncertain-effect and native gaps retained. Reproduced scanner findings require private security triage; no public vulnerability details. |
| P-AC6 | BLOCKED | historical + human/effect gates | T11 review/rework and exact new-Execution delivery remain pending. |
| P-AC7 | FAIL | deterministic source measurement | Current production-file reduction misses approved Plan target; other historical deletion measures retained at own revisions. |
| R-1 | UNVERIFIED | deterministic + CI | Technical coverage below; full install/upgrade/planner/skills surface not all requalified at current artifact. |
| R-2 | BLOCKED | native conversational proof absent | No fresh subscription-authenticated Claude session; metadata/CLI alone insufficient. |
| R-3 | BLOCKED | human acceptance absent | T11/T12/T14/Q6 and full real journey unresolved; release/CI not acceptance. |
| K1 | UNVERIFIED | real installation + CI | Private Ubuntu arm64 exact release install/reinstall/docs/man observed; complete first-run/upgrade/native matrix not proved. |
| K2 | UNVERIFIED | real installed reads | Identity, repositories, Provider links, context readiness inspected; full maintainable Project-resource lifecycle not rerun. |
| K3 | UNVERIFIED | real installed configuration | Selected immutable custom revision validated; default journey and current authoring/edit cycle not rerun. |
| K4 | UNVERIFIED | real definition + synthetic | Stage/agent fields/topology/ceiling observed; not every configurable control exercised with real Runtimes. |
| K5 | UNVERIFIED | synthetic + historical | Binding/codec/concurrency checks available; current real r1/r2 restart preservation absent. Legacy resumes excluded by ADR-0037 cutover. |
| K6 | BLOCKED | real Work Item read | Targets resolved; dual native Runtime initiation absent. |
| K7 | BLOCKED | real auth diagnostic | Claude not_logged_in, Codex inference unproven; no hidden API prerequisite or fallback used. |
| K8 | BLOCKED | synthetic + historical | New dependency-safe real collaboration, messages/artifacts/progress not observed. |
| K9 | UNVERIFIED | real help/JSON/man | Current inspection surfaces verified in bounded reads; no new Execution frontier/attempt trace. |
| K10 | BLOCKED | no new delivery | No new integrated outcome or exact delivery grant; old PRs not attributed. |
| K11 | BLOCKED | human gate | Historical rejection/rework Evidence preserved; pending T11 decision is not supplied by executor. |
| K12 | BLOCKED | aggregate | Current-head functional journey incomplete and acceptance gaps remain. |
| Q6 | BLOCKED | real OS controls; no native Runtime proof | V8 succeeds in bounded Linux namespace; separate fresh Codex/Claude V9, A/B and independent review absent. |
| V1 | UNVERIFIED | synthetic + installed reads | Offline corpus/link/hash checks and exact-release installed inventory; complete native parity/exclusions matrix not proved. |
| V2 | UNVERIFIED | synthetic + installed reads | Mismatch reported truthfully for global skills; all A/B/PATH/surviving-process native cases not repeated. |
| V3 | UNVERIFIED | real install/reinstall + synthetic | Exact release clean install and unchanged reinstall; pinned v1 installer unavailable, historical variants not all qualified. |
| V4 | UNVERIFIED | synthetic | Repository installer fault/concurrency coverage; full native process-interruption matrix not separately demonstrated. |
| V5 | UNVERIFIED | synthetic + CI | Exact-source CI upgrade journeys successful; complete independent A-return shared-state/docs/skills/man criteria not established here. |
| V6 | UNVERIFIED | synthetic + artifact validation | Archive integrity and documentary tamper refusals; full native ACL/swap/sentinel matrix not performed. |
| V7 | UNVERIFIED | real man reader | man -w selected exact installed page and man axiom rendered version/source; crossed A/B and every mapped reader case absent. |
| V8 | PASS | real OS-observed, no Runtime | Linux arm64 release install in network namespace, clean HOME/CWD with spaces, no checkout/home mount; all 26 content files read/hashed and links closed. External strace positive/negative/descendant controls observed. |
| V9 | BLOCKED | native Runtime proof absent | No fresh native sessions, retrieval controls or A/B mismatch matrix under a separately granted inference envelope. |

## Validation and artifact bundle

| Check / exact command | Exit / result | Scope |
| --- | --- | --- |
| `go test -count=1 ./...` | 0 / PASS | Full local synthetic/unit/integration/black-box suite; no paid Runtime proof |
| `go vet ./...`; `go build ./...`; `go mod verify` | 0 each / PASS | Release source, Go 1.27.3 Linux arm64 |
| `./scripts/check-go-quality.sh format`; `./scripts/check-go-quality.sh tidy` | 0 each / PASS | Read-only format and `go mod tidy -diff` |
| `./scripts/validate-repository.sh .` | 0 / PASS | Bootstrap, governance, sensitive-file checks; Runtime behavioral scenarios explicitly SKIP/UNVERIFIED |
| `./scripts/test-docs-offline.sh` | 0 / PASS, bounded | Local development archive `0.0.0-docs.offline`, clean source; tamper/extra/swapped/stale/binary refusals. Pinned v1 installer unavailable/UNVERIFIED. Not the published artifact's V8 proof |
| `go test -race -count=1 ./...` | 2 / BLOCKED | CGO disabled |
| `CGO_ENABLED=1 go test -race -count=1 ./...` | 1 / BLOCKED | `gcc` missing; package build failures, not an observed product race |
| `./scripts/check-go-quality.sh staticcheck` | 1 / BLOCKED | Tool absent from PATH |
| `PATH=/home/grokbot/go/bin:$PATH ./scripts/check-go-quality.sh staticcheck` | 1 / BLOCKED | Existing pinned Staticcheck 2026.2.1/v0.8.1 cannot decode Go 1.27 export data v5 (supports v4); no code diagnostic established |
| Private release install + supported unchanged reinstall | 0 each / PASS | Exact v0.25.0 archive/binary/docs hashes above |
| Public Project/Workflow/Work Item/docs reads | 0 after corrected syntax / PASS, bounded | Receipts include argv, exit and duration; readiness does not prove inference |
| Two unapproved run calls, no external-authority flag | 1 each / expected refusal | `authority_required`; empty public Execution lists before/after |
| Native `man -w axiom`; `man axiom` with exact installed MANPATH | 0 each / PASS, bounded | Expected release page selected/rendered, not full V7 A/B matrix |
| V8 OS-observed clean installation | 0 / PASS, Linux arm64 only | See procedure and observer summary below |
| Fixture `go test ./...` / `go vet ./...` (both repos) | 1 each / no packages | Initial fixtures contain README only; no generated Go outcome exists. Not a product defect or green validation |

The [requested exact-source native suite](https://github.com/rgomids/axiom/actions/runs/47232110240)
was observed `success` with headSha equal to this release source. Its macOS and
Linux suites, contracts, macOS smoke, Linux arm64 native acceptance and upgrade
journeys passed. These are the jobs' actual scopes, not real Codex/Claude MVP
acceptance or all Q6/V1–V9 controls. Current-head run listing also showed
[latest native suite success](https://github.com/rgomids/axiom/actions/runs/49156095608)
and [periodic monitoring failure](https://github.com/rgomids/axiom/actions/runs/49156907294).
The latter's published sanitized manifest reports a security-scanner failure;
the source and exact published binary scans were repeated privately with pinned govulncheck v1.8.0. Both JSON commands returned exit 0 but retained finding records; zero exit was not treated as security PASS. A private draft report was deduplicated against an empty advisory list, submitted and read back in draft state under SECURITY.md. Impact/exploitability and a patched Axiom artifact are not established. No public vulnerability details or fixes were published. No blanket all-CI-green
claim is made. Older native failures at the same SHA are retained in the observed
run list, not erased by later successes.

V8 procedure: `strace -f -e trace=%file,%network` observes a `bwrap` namespace
with `--unshare-net --unshare-pid`, read-only `/usr`, system alternatives and
verified `/inputs`, an empty `/tmp` and HOME, no checkout/maintainer-home mounts.
The release archive and verifier match SHA256SUMS before execution; the installer
at this source installs to `/tmp/prefix with spaces/bin` with private receipts.
Installed `docs inspect` verifies the artifact; the checker reads/hashes all
26 content rows, checks local link closure, attempts forbidden checkout/config
reads, repeats the checkout control in a descendant, and attempts a connection
to TEST-NET-1 address 192.0.2.1:443. All expected denials occurred. External
strace 6.8 recorded 360 successful documentary openat observations, two checkout
ENOENT controls (principal/descendant), one config ENOENT and one network
ENETUNREACH; raw trace remains private with its SHA-256. Observer stderr was
empty. This is no claim about vendor processes, retrieval or hostile same-UID
escape. The first setup attempt failed because awk's `/etc/alternatives` link
was unavailable (exit 127); binding only that system directory fixed the fixture,
without adding tools, credentials or changing the product. The initial simpler
namespace docs-inspection probe also returned exit 0.

Snapshots before/after matched for all 12 repository/surface pairs: HEAD, local
status/refs, remote refs, PR metadata and bounded Provider events for both repos.
Both Provider event responses were empty; absence in that endpoint is limited
observation, not a write audit. No remote delivery is claimed.


The [sanitized observation summary](evidence-axm-12-mvp-final-e2e-01.json) and
[checksum manifest](evidence-axm-12-mvp-final-e2e-01-checksums.json) are part of this PR.
Private command receipts/stdout/stderr and snapshots are under
`<lab>/evidence/MVP-FINAL-E2E-01`. The adjacent sanitized JSON summary and
checksum manifest bind selected observations and private log hashes; raw
Provider issue bodies, credentials, transcripts and raw access traces are not
published. One-off collectors remain outside the tracked tree.

Incorrect inspection spellings initially refused (project show `--project`,
workflow show without an exact reference, validate without `--file`, and
unsupported `project repository list`). Installed help supplied the corrected
forms. These are operator invocation errors, not product defects. Denied run
calls omitted `--authorize-external`; both returned exit 1/authority_required,
and the canonical Execution list remained empty. The unknown-agent input in
one such call was not reached: no selector-validation coverage is claimed.

## Findings, technical decisions and remaining gates

No new functional product defect was proven in this attempt; no product correction,
regression-test change, local candidate or corrective PR is claimed. One
qualification cycle, no blind repetition of five cycles. Authentication absence,
missing compiler and analyzer compatibility are environment findings; empty
README-only fixtures returning `no packages to test` are fixture facts.

T14 remains FAIL: all-tree production Go paths, excluding `_test.go`, counted
with `git ls-tree -r --name-only`, are 334 at
`0a65d9a90e907fe1904241a82878e0196418e351` and 328 at the release source.
Net −6 does not meet Plan 015's net −15 production-file target, including
replacements. The historical union/invariant deletion Evidence is retained;
its own source totals are not relabeled as current. Arbitrary deletion or a
silent waiver would not satisfy this criterion. No approved waiver was found.

Technical local decisions: preserve existing fixtures/global skills and use a
supported private installation; retain the exact immutable Workflow; preserve
the inference grant when subscription auth is observably absent; publish only
sanitized summaries. Alternatives considered were overwriting shared state,
changing Workflow or substituting Runtime/model: none is authorized or needed.
Independent engineering review of this Evidence PR remains pending; self-check
does not approve it. `deferred_findings=[]`: no optional feature was implemented.

Next independent work/gates:

1. Restore Claude subscription login on the same host. Revalidate grant/state
   and execute battery 03 once. New real failure after a corrective build needs
   its own inference grant; the original three-process allowance is not five
   revalidation grants.
2. Resolve the reproduced scanner findings through the private draft report.
   A private remediation/publication target is not yet authorized: this request
   excludes new infrastructure, and SECURITY.md prohibits public unpatched
   disclosure. No temporary private fork was created. T11
   `d96fa903-a44e-4dc2-a5a5-a956a6c7d80d` separately requires its actual human
   result review/rejection; no human gate was approved here.
3. Complete uncovered same-repository integration, immutable r1/r2/restart,
   native conversational initiation, recovery/rework and Q6/V9. Native proof
   requires source/observer controls beyond successful CLI output.
4. Prepare exact delivery envelope only from the eventual new Execution:
   repository, remote, branch, source/target HEADs, patch/tree/request digests,
   intended push/PR metadata and dedupe/read-back. No actionable delivery grant
   exists before those results; historical PRs cannot fill those fields.
5. Resolve unmet simplification scope through governed work or an explicit
   material human decision; finish independent review and a separate MVP
   acceptance decision. No merge, release, deploy, issue closure or acceptance.

One grouped **proposed, NOT AUTHORIZED** remaining inference envelope (excluding
the existing battery-03 grant): up to 23 processes on this Ubuntu, 300 seconds
each/6,900 aggregate process-seconds, concurrency at most two, low effort,
maximumAttempts=1, no retry/fallback/subagents/API keys. Allocation: two native
initiation sessions (one per Runtime), three same-repository integration agents
(one Claude writer, one Codex writer, one Codex read-only reviewer), two
rework/continuation processes (one per Runtime, only after actual human review),
and sixteen Q6 sessions (eight per Runtime: A, B, explicit paths, switched
PATH/man, same-label bytes, crossed corpus, absent, tampered). Pins stay
claude-haiku-5-5 / gpt-6.1-sol. Stop affected proof on refusal. Cost in currency
is not observable; this is a process/time ceiling, not a price promise. Exact
Q6 auth destinations/observer readiness must be established before that
allocation can run. No new credentials/infrastructure or external product
delivery is included. Further processes require a separately approved envelope.

Completion receipt on AXM-12 binds branch/base/commit, verified remote SHA,
Evidence PR and observed CI. Checkpoint: AWAITING_EXECUTION_REPORT/reconcile;
no continuation callback is presumed from a notification tool.
