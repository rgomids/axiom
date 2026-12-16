# AXM-12 — D4-EXECUTE-01

**BLOCKED** on 2026-12-15, ubuntu-arm-01. One native Claude qualification
process ran for **43.095768451690674 seconds** (conservative bounded invocation
wall time). No managed Attempt, Execution, scheduler, atomic claim or fixture
change was created. No retry, fallback, subagent or permission change followed.
**MVP remains NO-GO; human acceptance remains pending.**

## Authority and fresh preflight

The [execution prompt](https://linear.app/rgomids/issue/AXM-12#comment-de84adc7)
and [single dispatch](https://linear.app/rgomids/issue/AXM-12#comment-6f971916)
were read back against the [D4 grant](https://linear.app/rgomids/issue/AXM-12#comment-2294501f).
Preparation receipts 01/02/03 and Gate A authority were inspected without
repeating preparation or Provider effects. Local/remote HEAD was `9a7042ad`;
PR #407 was open/Draft with both checks successful on that baseline.

The private PREPARE-03 manifest and 34 artifacts, PREPARE-02 manifest and 798
artifacts, 2,205 preparation-01 files and historical clone snapshots matched.
Installed release, operator binaries, scheduler, frozen prompts/argv, fixture
HEAD/cleanliness/no-remote, exact Workflow selection/definition, unique local
link, historical Execution inventory and Runtime bindings revision 2 matched.
Project validation reported effective ready, without claiming model availability.
No prior attempt directory/claim or competing scoped runner was observed.

Following the frozen handoff, a separate private execution manifest bound the
real dispatch to the identical runner payload. Only manifest-reference fields
changed in the comparison config. Preparation, guard, recipe, permissions and
operator argv stayed intact. The frozen initiating prompt was supplied with
separate verified dispatch context. Hashes are in the adjacent JSON.

## Observed failure and process accounting

The sole native initiator used frozen Claude `claude-haiku-5-5`, effort `low`,
GNU timeout KILL at 300s, `dontAsk`, explicit allowlist and MCP disabled.
It read the dispatch inputs and help, but three public-read Bash calls were
denied. It stopped before authoring config or invoking the launcher. The
permission-matching root cause is **not established**. CLI exit 0 means a
normal report, not functional success. Vendor duration was 41,764ms; the
conservative externally measured invocation was 43.095768451690674s.

The operator's report incorrectly said the grant was untouched. Its invocation
is one of the five authorized processes and is counted here. Four processes
and 1,456.9042315483093 seconds were unconsumed; they are **not authority for
retry or a substitute launch**. The managed Claude writer, Codex writer,
Codex reviewer and native Codex inspector are all NOT_RUN.

Recorded timeout/runtime PIDs were absent after exit. Public Execution inventory
was exactly unchanged; the attempt directory and claim remained absent. The
fixture stayed clean at its frozen HEAD without any remote. Raw transcripts,
permission inputs, private identities and logs remain private; only hashes and
sanitized observations are published.

## Qualification and disposition

Native initiation is BLOCKED. Complete native lifecycle remains UNVERIFIED.
DAG collaboration, authenticated messages/acknowledgements, result artifacts,
writer commits, serial integration, reviewer provenance, two-interface Execution
identity, `go test` and `go vet` are **NOT_RUN**. No synthetic result substitutes
for these missing functional proofs. No new Execution ID or snapshot exists.

Repository/JSON/checksum/staged validation and publication are reported in the
completion receipt. Gitleaks is unavailable; nothing was installed. Full product
tests are NOT_RUN for this Evidence-only change. Proportional executor
engineering/security self-review found no publication blocker in the sanitized
Evidence; it is not independent review or human acceptance.

The historical matrix, T14/P-AC7 FAIL, security embargo and D2/D3/D5/D6 dispositions
are unchanged. No fixture push/PR, merge, release, deploy, closure or acceptance.
Next gate: **REVIEW_AND_RECONCILIATION** by Maestro. Any changed permission
protocol or new inference requires separate authority; no automatic continuation
or new execution is dispatched. Checkpoint: **AXM-12 AWAITING_EXECUTION_REPORT**.
