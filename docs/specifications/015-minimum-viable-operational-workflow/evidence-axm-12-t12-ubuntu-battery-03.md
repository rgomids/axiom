# AXM-12 — T12-UBUNTU-BATTERY-03

**BLOCKED_BEFORE_LAUNCH / NO-GO**, 2026-12-15, ubuntu-arm-01 Linux arm64.
One public `workflow run` call refused with exit 1 / `runtime_not_configured`.
Zero new Executions, Attempts, managed processes and process-seconds. No retry,
fallback, model probe, subagent or second run call. The engineering executor is
separate from managed processes. The external operator smoke test is excluded.

## Baseline and preflight

Clean Evidence branch `docs/axm-12-mvp-final-e2e` at
`3f046038205ebcca6ea0006f9d89968beaeadfba`, matching remote. PR #407 read back
open/Draft. Main and v0.25.0 tag resolved to
`089f0f9159af9200d56a83d9eeab7ab42e188995`.
Private installed binary SHA256:
`19eb8a14e452937c212d1940152128cf0b9342dd7c6a13ead6d3d3bb1f23c4c4`.
Installed docs inspector returned verified and compatible. Both Runtime skill
sets reported files mismatch / loaded unknown, identically to attempt 02;
this is no new native skill qualification and was not repaired.

Subscription diagnostics observed Codex ChatGPT and Claude claude.ai Pro,
loggedIn true. No API-key/provider override names were present. No credentials
were changed; authentication does not prove model availability or billing.
Both private clones were owned by UID 1002 and clean. HEADs and local/remote
refs matched the preserved attempt 02 snapshots. Project identity, Repository
paths, linked library Work Item and selected Workflow matched the dispatch.
Workflow `ubuntu-t12` r1 digest remains
`80b733ae0281f99c4b5f6714db078952580242dbd7fd6b05e623adb86f550df8`.
Its definition matched the preserved JSON structurally. No Workflow/store edit.

## Refusal and executor error

Public Runtime binding/profile list returned `state: fresh`, revision 0, with
no configured bindings or Profiles. Detected installed executables do not
establish configured bindings. Explicit Workflow Runtime/model/effort values
avoid a mandatory Profile, but do not supply a configured executable binding.
**The executor should have stopped on that configuration observation during
preflight.** Instead it made one avoidable run call, which refused safely.

The recovered proposal used the private v0.25.0 executable, retained the explicit
reviewer read-only instructions and added only the authorized cli/reviewer
`gpt-6.1-sol` model selections. No extra authority flags were supplied.
The exact argv, exit, timestamp and wall duration are in the adjacent JSON.
That CLI wall duration is not managed process time.

Expected: configured executable bindings before launching the authorized three
processes. Actual: `runtime_not_configured`, no Execution ID or attempt.
At the unchanged source, `internal/runtimeapplication/invocation.go:162–164`
refuses a missing resolved executable. `cmd/lingo/execution_run.go` maps that
error to this public category. No new product defect has been demonstrated.
No repair or replay was attempted; configuration recovery is a separate task.
ADR-0039 unrestricted Stage permissions were preserved and were not the blocker.

## Postflight and qualification

Both canonical Execution lists were empty. All 20 before/after comparisons
were identical: HEAD, branch, Git status, remotes, local refs, remote refs, PRs,
available repository events, worktrees and tracked-file/index inventory for
each clone. No local commits or reviewer worktree were created. Existing WIP
and historical artifacts were preserved. No E2E remote write was performed by
the executor. No remote change was observed on the compared surfaces.

These observations cannot exclude transient writes or unexposed Provider
operations. Events API is a bounded recent feed, not a complete audit log.
No continuous OS process trace was collected; zero managed launches is supported
by the pre-dispatch refusal path, canonical empty lists and process snapshots.

All real collaboration assertions remain NOT_RUN for this battery: writers,
concurrency, authenticated messages, artifacts, local commits, tests and the
dependent read-only reviewer. The inherited 47-row matrix is preserved without
promotion: **2 PASS, 2 FAIL, 21 BLOCKED, 3 NOT_RUN, 19 UNVERIFIED**.
T12 remains BLOCKED, T14/P-AC7 FAIL, Q6/V9 and human acceptance pending.
D1 login was revalidated; D2/D3/D5/D6 remain pending and D4 is NOT_AUTHORIZED.
The three-process/900-second grant has no managed consumption, but this report
does not authorize automatic redispatch or a second call.

## Evidence and handoff

The adjacent structured JSON contains snapshots, comparison hashes, full
47-row inherited matrix, decisions, limitations and receipt fields. The checksum
manifest binds public Evidence and selected private observations. Raw logs,
auth identities and Provider bodies stay in the private lab.

Only sanitized Evidence is authorized for non-forced push to the existing
Draft PR #407. Commit/remote/CI fields are finalized in the separately delivered
completion receipt to avoid self-referential commit hashes. No Linear publication
is authorized: `linear_published: false`. No merge, release, acceptance or closure.

Next gate: **REVIEW / RECONCILIATION**. Restore and validate private Runtime
bindings through supported public interfaces under a separately reconciled
configuration task, then have Maestro determine any renewed dispatch. Do not
repeat this battery automatically. No full deterministic suite was repeated.
