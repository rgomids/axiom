# AXM-12 — D4-EXECUTE-03 corrective preparation

**PREPARATION_VALIDATED_AWAITING_FINAL_BINDING**. Operational attempt
`D4-EXECUTE-03-PREPARE`, Phase A only, 2026-12-16, ubuntu-arm-01 / Linux arm64.
Qualification consumption: **0 processes, 0 seconds**. Phase B and every new
functional proof remain **NOT_RUN**. The candidate was not activated.

The [option A decision](https://linear.app/rgomids/issue/AXM-12#comment-82ff1eee)
was read back: Rafael Gomides, 2026-12-16 16:35 BRT, recorded by Maestro.
It authorizes the single permission correction and a separately gated last
corrective attempt. Its embedded JSON `authority_ref` points to the previous
completion; this preparation uses the actual decision permalink above and its
explicit decision text, consistent with the current user instruction. No
historical completion is treated as new authority. Maestro must dispatch Phase B
separately after final binding validation; this engineering session cannot do so.

## Permission diagnosis and candidate

Historical result remains **BLOCKED_NATIVE_WRITE_DENIAL**: one structured Write
denial, exit 0, no config/claim/runner/Execution. The grounded diagnosis is
**MISCONFIGURED_FILE_PERMISSION_RULE**, not a confirmed vendor or Axiom defect.
Installed Claude is **2.1.312**; exact executable identity, local version/help and
the historical attempted target/content were inspected privately.

The [official permission documentation](https://code.claude.com/docs/en/permissions)
maps file writes to `Edit(path)` rules and absolute paths to `//path`.
CLI single-slash patterns anchor at the primary working directory. Thus both
the tool rule and anchoring need correction. Current docs are not proof of the
installed version's matcher. Installed help exposes no supported offline matcher
evaluator. **NATIVE_PERMISSION_MATCHING: UNVERIFIED**;
**VENDOR_MATCHER_EXECUTION: NOT_RUN**.

Exactly one functional substitution was prepared:

```text
- Write(/home/grokbot/axiom-e2e/axm-12/ubuntu-20261121-t12/d4-prepare-02/operator-inputs/**)
+ Edit(//home/grokbot/axiom-e2e/axm-12/ubuntu-20261121-t12/d4-prepare-02/operator-inputs/**)
```

Structured comparison preserves every other operator field, including inspector,
tools, Bash patterns, dontAsk, permission-prompts, setting-sources, MCP, add-dir,
HOME/environment, cwd, model, effort and timeout. Only the two argv representations
and their derived digest differ. `Edit` was not added to `--tools`; Write remains
the writing tool. Effective configuration and settings-source hashes are unchanged.

**DOCUMENTED_RULE_STATIC_VALIDATION: PASS**. The isolated model explicitly checks
single slash, double slash, HOME and cwd anchors. Historical single slash resolves
beneath the primary cwd; changing only Write's slash still fails the documented
tool-rule condition. Candidate scope includes the exact expected config and excludes
sibling directories, another laboratory, similar prefixes, traversal and symlink
escape. Synthetic positive/negative files were written only in separate private
state. The actual directory chain has no unexpected symlinks; existing user-owned
components have no group/other write bits. The actual attempt directory is absent.
This model is not the vendor matcher.

The operation audit covers Read, Glob, Grep, Skill, Write and Bash for both
operators. Every candidate Bash example matches a retained allow rule and uses one
absolute command with inherited environment, without env/cd/export/alias/pipe or
composition. Launcher shape and exact config destination remain frozen.
The [tools reference](https://code.claude.com/docs/en/tools-reference) describes
Write as creating files. Static inspection of the installed Write implementation
also shows parent creation in its normal write path; no mkdir permission was
added. Native parent creation and tool lifecycle were not executed or promoted
to PASS. The inspector requires only read-only public inspection.

## Guard and integrity

The original scheduler's `qualification_guard(config)` was imported without
bytecode writes and called directly. Neither `launch` nor `supervise` was called.
The positive synthetic manifest used the exact frozen runner payload and **real
read-only public immutable Workflow selection**, without mocks. Negative checks
reject wrong hash/reference, obsolete preparation manifest, functional payload,
Workflow/Project/Work Item/Repository identities, missing dispatch and binary digest.
Eighteen matrix cases passed, including independent controls and explicit guard
capability boundaries. The inert candidate itself is rejected by the guard.

The guard checks payload equality, binary, roots, public Workflow and deadline;
it does not independently verify human authority, permission descriptors, general
artifact hashes or freshness. Separate preparation controls reject absent or
incompatible authority, divergent permissions, changed required artifact digest
and obsolete attempt identity. A consumed historical authorized manifest can
still pass the guard: its authority must be rejected independently. No such
manifest was launched. These controls must be rebound to final artifacts by Maestro.

Scheduler and runner are the same frozen private file, SHA256
`a6ddf5287035a4bd84a1943ccd57c3596b7bc70ade3e76ec559637334dede52f`.
Guard source digest and encoding are recorded in JSON. No runner, scheduler,
guard, Workflow r1 or functional runner payload changed. Internal
`D4-EXECUTE-01` label and config destination remain required by the frozen contract.
Prompt changes are confined to attempt/manifest/authority references, corrected
historical consumption and Write/tool-rule clarification; the corrected Bash
protocol and functional objective remain intact.

Preflight verified entry local/remote HEAD
`ae17327146354d3236a3501a2738d47f93f32ca8`, open Draft PR #407 and successful
entry CI. Installed binary hash, v0.25.0 source
`089f0f9159af9200d56a83d9eeab7ab42e188995`, subscription authentication and
bindings revision 2 matched. All 57/798/34 sealed preparation entries and 83
EXECUTE-02 preparation entries matched; prior execution manifest and prompt
matched their supplied digests. Project, linked Issue #4, Workflow and public
Execution inventory matched prior snapshots. Fixture remains clean at
`d42a34097e3bb8f019441d2d66ecf317ed962c54`, without remote.

Scoped observations found no native qualification/scheduler process, duplicate
active lab dispatch, config, claim, runner record or Execution identity. The
before/after snapshots bracket reconciliation, not the start of this engineering
session. They do not prove absence of every transient filesystem/network effect.

## Handoff and accounting

Private candidate manifest SHA256:
`9cfc15461dfb054932429b3329b537192708813ed542a99a3dcd12d7ff40bdf9`.
Private artifacts reside in the incremental `d4-execute-03` lab directory;
historical files remain preserved. [Sanitized JSON](evidence-axm-12-d4-execute-03.json)
and [checksums](evidence-axm-12-d4-execute-03.sha256) record candidate digests,
test cases and the AWF receipt snapshot. Exact-byte argv-file digest and compact
descriptor argv digest have explicitly different encodings.

History is **2 Claude, 0 Codex, 68.23014777246863 seconds**; this preparation
adds zero. The decision's cumulative ceiling is **7 processes (4 Claude,
3 Codex), 1568.23014777246863 seconds**. Numeric balance is five processes
(2 Claude, 3 Codex), 1500 seconds. Numeric balance grants no dispatch here.

**Final-reference guard: NOT_RUN_AWAITING_FINAL_BINDING**. Final manifest,
final guard timestamps and first qualification start remain null. No
READY_FOR_D4_EXECUTION or verified final pre-dispatch timing is claimed.
Maestro must freeze real final references, run guard positive/negative checks and
complementary controls, record the required timestamp ordering, and invalidate
readiness on any subsequent content change. Claude must create the real config.

**PRE_DISPATCH_BINDING_VALIDATION_INCOMPLETE** remains historical for attempt 02;
these prospective tests cannot repair it retroactively. The 47-row matrix is
unchanged. D3-C T14/P-AC7 retains FAIL/deferral; D5 human T11 and D6
delivery/acceptance remain pending. NO-GO remains. No D2 embargoed content,
Provider write, Linear publication, Cursor notification, fixture push, merge,
release, deploy or acceptance.

Repository validator, JSON/checksums, diff and staged sensitive-file checks are
required before publication. Gitleaks is **NOT_AVAILABLE**, not PASS. The private
final receipt records actual checks, commit, non-forced push, remote SHA and CI
readback; this versioned JSON is a pre-commit snapshot, avoiding a self-referential
commit claim. PR #407 remains Draft.

AWF-EVENT:v1
<!-- axiom-workflow-event:v1 -->

Event `AXM-12:implement:D4-EXECUTE-03-PREPARE:completion`, `stage.completed`
for Phase A only. Next gate: **PREPARATION_VALIDATED_AWAITING_FINAL_BINDING**.
Receipt is returned to Maestro for authorized publication; executor publication
to Linear is not authorized.
