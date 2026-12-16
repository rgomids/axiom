# AXM-12 — D4-PREPARE-02

**PARTIAL / BLOCKED_PREPARATION / NO-GO**, 2026-12-15, ubuntu-arm-01,
Linux arm64. **Gate A: BLOCKED / AUTHORIZATION_REQUIRED. Gate B: PASS for
bounded synthetic scheduler preparation.** Native tool lifecycle remains
**UNVERIFIED** and native conversational initiation **NOT_RUN**.

Qualification consumption: **0 processes, 0 seconds**. The complete D4 grant
remains **5 processes / 1,500 aggregate seconds**. No real Workflow run,
qualification operator, model probe, Issue creation/change, Work Item link,
fixture push, PR creation or Linear publication occurred.

## Authority and preservation

The effective Maestro dispatch explicitly limits this attempt to scheduler
preparation and synthetic tests. Integration-Issue authority is pending; the
[D4 grant](https://linear.app/rgomids/issue/AXM-12#comment-2294501f) is not Issue
authority. The [prior blocked receipt](https://linear.app/rgomids/issue/AXM-12#comment-6fb076d5)
and [preparation 01](evidence-axm-12-d4-prepare-01.md) remain historical.
No earlier decision was interpreted as permission to create an Issue. The final
Issue title/body were prepared privately from the existing fixture contract,
without expanding it. No Provider or linking operation was attempted for Gate A.

Entry local and remote HEAD matched
`c3e84562c245c6f3b79c34398a89e2b73580cf16`; PR #407 was open/Draft, with observed
entry PR Checks and delivery-metadata successful. Installed v0.25.0 binary SHA256
remained `19eb8a14e452937c212d1940152128cf0b9342dd7c6a13ead6d3d3bb1f23c4c4`.
Installed documentation integrity verified. All 2,108 regular files of the
private release-source archive matched
`089f0f9159af9200d56a83d9eeab7ab42e188995`.

All Axiom observations used explicit absolute lab state/project roots. Before/after
hash inventories confirm unchanged qualification state, Projects, both historical
clones and all 2,205 preparation-01 files. Its manifest remains
`e082ad5908e63c8f488a7ed36e51d30563efe978d0e8d0bf03eaf0a401832f05`.
The integration fixture remains clean at
`d42a34097e3bb8f019441d2d66ecf317ed962c54`, without a remote. Public inventory
still contains only historical Execution
`78004e9d-f6cb-4560-b050-af51b2c83e21`, unchanged. No matching installed
qualification runner was observed. These are scoped snapshots, not a universal
host or Provider audit; unrelated host activity is not classified as D4 usage.

Both bindings remain enabled at revision 2. Private skill status confirms
skill-set/compatibility 3, four equivalent skills and current receipts for each
Runtime. Global older receipts were preserved. Byte compatibility does not prove
native discovery/loading. Both historical Work Item links remain unchanged;
there is no integration link and no new source-scope proof.

The immutable D4 Workflow remains `ubuntu-t12-d4-same-repository` r1, digest
`43f77fdcb64390d590f13cf556ba8b4bc78604e448dea52408eea06ac969b003`, unselected.
Full public definition read-back equals preparation 01: Claude A, dependent Codex
B, Codex reviewer dependent on both, one Repository/Stage DAG, low, 300s and one
attempt each, schema-2 30s command validators and unchanged message/effect bounds.
Historical selected `ubuntu-t12` r1 remains digest
`80b733ae0281f99c4b5f6714db078952580242dbd7fd6b05e623adb86f550df8`.
No Workflow publication or selection was performed.

## External scheduler and identity

Release `execution_run.go`, `Engine.Run`, OS process runner, cancellation,
locking and public inspection contracts were inspected. Run is synchronous;
SIGINT/SIGTERM/SIGHUP cancels its context and managed process groups. There is
no claimed public detach flag. A foreground operator cannot safely wait for the
whole serial managed pipeline inside its own 300s limit.

Selected: already installed tmux 3.4, a private Unix socket/session with no global
configuration, and a deterministic Python supervisor with Linux child-subreaper
ownership. No service, autostart, network listener or global installation was
added. Raw nohup/setsid and tmux alone lack the required retained claim, result
correlation and cleanup. The launcher/supervisor share one private module;
their identical digest is recorded in the adjacent JSON.

The mechanism records one permanent atomic attempt claim, config hash,
timestamp and PID/PPID/PGID/SID/boot/start-tick identity; redirects private stdio;
captures exit and terminal observations; and supports controlled cancellation.
Residual children are detected, stopped and reaped. Their presence is a failure
even if cleanup succeeds. Unconfirmed cleanup retains supervisor ownership and
UNKNOWN evidence. A failed or ambiguous launch never clears its claim or retries. The authorized
attempt directory is frozen too; a copied config in another directory is refused
before claim or spawn.

The future identity policy snapshots public Executions before launch and requires
exactly one new ID matching start time, Project, Work Item and Repository. Public
Stage status checks its canonical binding. List represents a Work Item with
resource/externalId; Stage uses the release's encoded Work Item token. Actual
historical read-only projections validated this distinction. The immutable
definition digest and frozen Execution workflow snapshot digest are also distinct;
the selected definition is verified and both identities are retained separately.
No synthetic identity was inserted into qualification stores.

Ambiguity revokes the inspector handoff and stops progression without relaunch.
The future deterministic caller must repeat the public identity checks immediately
before the sole inspector starts. The inspector receives that exact ID and only
read operations; suggested retry/continuation commands are not authority.

The real-launch guard requires a future complete readiness manifest and separately
verified execution dispatch with an exact concrete runner config. This blocked
manifest cannot launch. The negative guard was tested before claim/spawn.
Synthetic mode is confined to the isolated synthetic laboratory.

## S1–S10 and release harnesses

All tests below **PASS only within their stated synthetic scope**. Stores,
fixtures, HOME and fake runtimes were separate from qualification; no vendor
executable was replaced, credential copied or Provider written.

| Test | Deterministic observation |
| --- | --- |
| S1 | One initiating process launches one recorded runner/supervisor. |
| S2 | Initiator exits normally; runner and three scripted children finish later. |
| S3 | Process identities retained; initiator and runner sessions/groups differ. |
| S4 | Exit code, artifacts and terminal public-projection observation collected. |
| S5 | Managed failure exits 7 with one attempt; release Engine stops successors. |
| S6 | Deadline cancels once, exit 124; release Engine timeout/cancel checks pass. |
| S7 | Sequential duplicate refused; eight concurrent calls yield one launch. |
| S8 | Unique inventory delta/binding accepted; zero/multiple/wrong identities refused. |
| S9 | Controlled stop and residual-child cleanup verified; no recorded process or private session remains. |
| S10 | A 0.15s hard operator deadline leaves an approximately 1s runner supervised; full policy arithmetic and release timeout logic checked. |

The same detached mechanism ran **14 existing top-level release tests**, seven
Stage Engine tests and seven public CLI/operator-budget tests, with deterministic
fake runtimes and temporary stores. Both binaries exited 0; final supervised
elapsed times were **10.914s** and **34.210s**. Selected cases include per-agent
timeout override, managed/group cancellation, interrupted-runner state, command
failure/timeout, dependent same-Repository integration, failed integration checks,
no replay and operator fake-clock budgets. This does not qualify real messages,
writers, native operators or the MVP. Compiler: Go 1.27.3; the frozen validation
executable digest is unchanged. No new canonical-CI-toolchain qualification is
claimed.

Initial private harness failures exposed an overlong Unix socket path and a stop
test racing handler installation. Both were corrected and the final mechanism
retested; failed observations were retained. These are synthetic engineering
iterations, not qualification retries or demonstrated product defects.

## Native argv, permissions and deadlines

Private artifacts freeze absolute executable identities, versions and hashes,
exact argv/environment/cwd, prompt hashes, private skills and permissions.
Claude 2.1.312: print mode, `claude-haiku-5-5`, low, dontAsk with narrow tool/command
permissions, no bypass or MCP. Codex 0.165.0: exec, `gpt-6.1-sol`, low, read-only,
approval never and multi-agent disabled. Vendor auth remains at its original
location; no credential/global configuration changes occurred. Operator permissions
are separate from the unrestricted managed-Stage launcher in
[ADR-0039](../../decisions/0039-unrestricted-runtime-stage-processes.md).

Each native operator is wrapped by GNU timeout with KILL at 300s and no grace or
retry. Managed attempts independently retain 300s. Five maxima compose 1,500s
aggregate inference-process time, including each process's own waits.
Runner/supervisor and deterministic validation elapsed time are measured separately.

The operational cancellation trigger is **1,440s**: 900s managed inference +
300s for ten validator invocations + 42s process-stop/terminal reserve + 198s
explicit filesystem/Git/observation reserve. Public observations can add up to
two 5s calls before the check; runner shutdown then has 30s. Unconfirmed cleanup
remains owned/UNKNOWN. The reserve is an operational choice, not a proven product
completion wall-time bound; all filesystem/Git operations lack such a bound.
This never extends any AI process's 300s or the grant. A short simulation alone
does not establish maximum-duration native behavior.

Installed help and official [Claude tool documentation](https://code.claude.com/docs/en/tools-reference)
and [Codex command documentation](https://learn.chatgpt.com/docs/developer-commands?surface=cli)
were consulted. No documented no-inference Claude conversational Bash invocation
was found. Codex's standalone sandbox diagnostic refused command execution without
a named permissions profile; none was added. These diagnostics do not prove the
conversational shell lifecycle. No native operator was started.

**DETACHED_RUNNER_SYNTHETIC: PASS. NATIVE_TOOL_LIFECYCLE: UNVERIFIED.
NATIVE_CONVERSATIONAL_INITIATION: NOT_RUN.** The remaining conversational action
is part of the future battery, not a requirement to consume inference during
preparation. The intended future proof is native discovery/selection and explicit
use of an external scheduler; calling a prepared script alone does not prove
full conversational discovery or a public async API. Host reboot, hostile same-UID
escape and forced destruction of supervision are outside this bounded proof.

## Disposition

The new private manifest SHA256 is
`3c7b47768683f88bfc2f08f1590b9b1f8b9f0de2c283032fc6bd70ce2e36e422`.
Adjacent JSON/checksums bind the sanitized report to its private artifacts;
private scripts, paths, prompts and raw observations are not published.
Repository and staged/secret-scan outcomes are finalized in the completion receipt.
The executor performed proportional engineering/security self-review; this is
not independent review or human approval.

The 47-row matrix remains **2 PASS, 2 FAIL, 21 BLOCKED, 3 NOT_RUN, 19 UNVERIFIED**.
T14/P-AC7 remains historical **FAIL**. D3-C scope disposition was not changed by
this scheduler-only dispatch and is not a technical PASS. No product/spec/ADR,
historical Evidence, Execution or security disposition was changed. The NO-GO
remains; no merge, release, deploy, acceptance or closure is authorized.

Next: Maestro obtains the specific integration-Issue authorization; then resolve
Issue identity/read-back and coherent public local linking. Only after fresh
consolidated readiness may the exact D4 Workflow be selected with public
preview/apply/read-back. Real execution requires a separate dispatch. The root
AWF-EVENT:v1 completion comment is prepared privately for Maestro, with
`linear_published: false`. **Next gate: BLOCKED_PREPARATION.**
