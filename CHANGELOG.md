# Changelog

## Unreleased

### Bug fixes

- Stop rejecting Runtime authentication by environment variable names, including
  Claude Desktop routing and settings `env` entries; preserve vendor login,
  executable identity and explicit non-environment configuration checks.
- Add Project context and observed Axiom version headers to conversational
  skill responses, preserving unmodified explicit JSON output.

### Features

- Effective Project context with a persistent local default, isolated session
  override, explicit-selector precedence and fixed Execution binding (#233).

- Project Runtime/Profile policy v2, explicit legacy-v1 projection, inspectable
  pre-execution selection and stale-decision blocking ([#140](https://github.com/rgomids/axiom/issues/140)).
- Lingo observes Runtimes itself: executable identity without running it, and
  `axiom-skills` as the only capability it proves. Dispatch blocks unless the
  command profile matches the reviewed credential reference and executable.
- `axiom-work-item-run` and `axiom-work-item` teach the reviewed preview →
  `previewDigest` → `--runtime-preview` start; an owned v0.6.0
  `axiom-work-item-run` is replaced in place on upgrade.
- `project install --source` accepts `--repository <key>=<absolute-path>` so an
  authored manifest that declares Repositories and a Runtime/Profile policy can
  be installed.

### Breaking changes

- Workflow start requires explicit role, complexity and capabilities and a
  reviewed resolution digest; omitted Runtime no longer defaults to Codex.
  Projects created by `project configure` carry no policy and block until an
  authored policy is installed.

## [0.25.0](https://github.com/rgomids/axiom/compare/v0.24.2...v0.25.0) (2026-12-03)


### Features

* **runtime:** run Codex and Claude stages without permission prompts ([#403](https://github.com/rgomids/axiom/issues/403)) ([5cd783b](https://github.com/rgomids/axiom/commit/5cd783bd2ac8189a1b9c85a790472b5335139c78))


### Bug Fixes

* **workflow:** preserve and enforce canonical stage concurrency ([#405](https://github.com/rgomids/axiom/issues/405)) ([4270d5e](https://github.com/rgomids/axiom/commit/4270d5eabcca09430c382a0488562e31f7d07934))

## [0.24.2](https://github.com/rgomids/axiom/compare/v0.24.1...v0.24.2) (2026-11-17)


### Bug Fixes

* **workflow:** correct recovery guidance and sandbox denial diagnostics (AXM-12) ([#401](https://github.com/rgomids/axiom/issues/401)) ([51d576c](https://github.com/rgomids/axiom/commit/51d576c98666e5fe1b6237fcc8579fef131460ba))

## [0.24.1](https://github.com/rgomids/axiom/compare/v0.24.0...v0.24.1) (2026-11-14)


### Bug Fixes

* **workflow:** make sandboxed writer capture recoverable (AXM-12) ([#399](https://github.com/rgomids/axiom/issues/399)) ([8e50e76](https://github.com/rgomids/axiom/commit/8e50e7690ae456537361f84daef54a1a406c3bea))

## [0.24.0](https://github.com/rgomids/axiom/compare/v0.23.6...v0.24.0) (2026-11-12)


### Features

* **workflow:** integrate same-repository writers from workflow run ([#396](https://github.com/rgomids/axiom/issues/396)) ([456cbae](https://github.com/rgomids/axiom/commit/456cbaec86e0c9918e7d593afc1e5ea88a184849))


### Bug Fixes

* **delivery:** restore squash metadata of PR [#390](https://github.com/rgomids/axiom/issues/390) ([#397](https://github.com/rgomids/axiom/issues/397)) ([18eb12e](https://github.com/rgomids/axiom/commit/18eb12eef76b3e91aa09f9427c4efd9b80791568))
* **local:** report untrusted ancestor ownership ([#392](https://github.com/rgomids/axiom/issues/392)) ([eb02102](https://github.com/rgomids/axiom/commit/eb02102979888d2e632daeb7522ee36e59f0a8da))
* **workflow:** report missing exact Workflow reference ([#391](https://github.com/rgomids/axiom/issues/391)) ([7103a25](https://github.com/rgomids/axiom/commit/7103a25a3bb477e0a03198233ffdcfbc845f297f))

## [0.23.6](https://github.com/rgomids/axiom/compare/v0.23.5...v0.23.6) (2026-11-08)


### Bug Fixes

* **workflow:** let humans reject and review results with a retained note (AXM-12) ([#384](https://github.com/rgomids/axiom/issues/384)) ([c3ef13f](https://github.com/rgomids/axiom/commit/c3ef13f0165e1a7a7d7e9bf708d51bde283b5545))

## [0.23.5](https://github.com/rgomids/axiom/compare/v0.23.4...v0.23.5) (2026-11-07)


### Bug Fixes

* **workflow:** unblock real two-Repository Codex+Claude Executions (AXM-12) ([#382](https://github.com/rgomids/axiom/issues/382)) ([e001459](https://github.com/rgomids/axiom/commit/e0014595d25da271cd007a6c9698b4363001588b))

## [0.23.4](https://github.com/rgomids/axiom/compare/v0.23.3...v0.23.4) (2026-11-06)


### Bug Fixes

* **local:** keep in-process store readers from starving writers ([#380](https://github.com/rgomids/axiom/issues/380)) ([eb9f158](https://github.com/rgomids/axiom/commit/eb9f158e4ab0b71cd320658e2fec2b3baec83b53))
* **stageexecution:** bound exchange stub waits by the attempt context ([#379](https://github.com/rgomids/axiom/issues/379)) ([0e1badb](https://github.com/rgomids/axiom/commit/0e1badb007dd9fde54ab61160b4b1a888e58c0e3))

## [0.23.3](https://github.com/rgomids/axiom/compare/v0.23.2...v0.23.3) (2026-11-06)


### Bug Fixes

* **ci:** give the dogfood fake Issue a title for Work Item freezing ([#377](https://github.com/rgomids/axiom/issues/377)) ([39cb200](https://github.com/rgomids/axiom/commit/39cb20032aabfd70a12be3a91438c4fb8c39cff0))
* **workflow:** unblock AXM-12 real execution validation ([#376](https://github.com/rgomids/axiom/issues/376)) ([8daeef7](https://github.com/rgomids/axiom/commit/8daeef7ff4c2cc041d7639f942c4c002fdf99f80))

## [0.23.2](https://github.com/rgomids/axiom/compare/v0.23.1...v0.23.2) (2026-11-05)


### Bug Fixes

* **install:** accept canonical Execution state on owned upgrade ([#374](https://github.com/rgomids/axiom/issues/374)) ([d9fb899](https://github.com/rgomids/axiom/commit/d9fb89925b6305681b3bfa9b81f18f6f6c1b4c6e))

## [0.23.1](https://github.com/rgomids/axiom/compare/v0.23.0...v0.23.1) (2026-11-04)


### Bug Fixes

* **execution:** release bounded pre-spawn launch corrections ([#369](https://github.com/rgomids/axiom/issues/369)) ([#372](https://github.com/rgomids/axiom/issues/372)) ([6393ce7](https://github.com/rgomids/axiom/commit/6393ce773ddf5942b10ccc724e3f73d2fb4ddd00))

## [0.23.0](https://github.com/rgomids/axiom/compare/v0.22.3...v0.23.0) (2026-11-04)


### Features

* **cli:** make Work Item refusals recoverable for smaller models ([#365](https://github.com/rgomids/axiom/issues/365)) ([08e5e21](https://github.com/rgomids/axiom/commit/08e5e21df9fd8b01b8c07f866b39ff2d0354974d))
* **workflow:** canonical Execution and parallel ready tasks (AXM-42) ([#366](https://github.com/rgomids/axiom/issues/366)) ([3daa3a9](https://github.com/rgomids/axiom/commit/3daa3a9f03b41975bdfe3ece2d675d2c37378863))


### Bug Fixes

* **ci:** restore native suite after canonical Execution cutover ([#367](https://github.com/rgomids/axiom/issues/367)) ([5f32921](https://github.com/rgomids/axiom/commit/5f329212ff9e79408768a77c6e77fc51f4ec6ce9))

## [0.22.3](https://github.com/rgomids/axiom/compare/v0.22.2...v0.22.3) (2026-10-27)


### Bug Fixes

* **runtime:** remove environment-name authentication rejection ([#362](https://github.com/rgomids/axiom/issues/362)) ([a319f2b](https://github.com/rgomids/axiom/commit/a319f2bc4b70a62220308971b55330cbbebd826a))

## [0.22.2](https://github.com/rgomids/axiom/compare/v0.22.1...v0.22.2) (2026-10-26)


### Bug Fixes

* clarify Claude authentication and add response context ([#360](https://github.com/rgomids/axiom/issues/360)) ([5cc8cb4](https://github.com/rgomids/axiom/commit/5cc8cb4ff3c0461cb49a3d7c2c048fdba910264f))

## [0.22.1](https://github.com/rgomids/axiom/compare/v0.22.0...v0.22.1) (2026-10-26)


### Bug Fixes

* **ci:** check the candidate as the next release's previous ([#355](https://github.com/rgomids/axiom/issues/355)) ([c00156f](https://github.com/rgomids/axiom/commit/c00156f169f8aad3032e3c47e47539f02da12876))
* **delivery:** propose squash metadata corrections automatically ([#354](https://github.com/rgomids/axiom/issues/354)) ([943a804](https://github.com/rgomids/axiom/commit/943a80474b2928340fa21b80dfa10fd3c572b943))
* improve runtime profile diagnostics and project setup wizard ([#356](https://github.com/rgomids/axiom/issues/356)) ([4799c65](https://github.com/rgomids/axiom/commit/4799c65f5cc5199ca9fe26cd1584d971aa0bf2e8))
* **release:** fetch previous archive named by its checksum inventory ([#352](https://github.com/rgomids/axiom/issues/352)) ([fd37a1b](https://github.com/rgomids/axiom/commit/fd37a1b3e3fa4afddc76d4a051335f99ad3d7fb6))
* **release:** start releases only from a natively qualified main ([#353](https://github.com/rgomids/axiom/issues/353)) ([158c5fe](https://github.com/rgomids/axiom/commit/158c5feb78d1c292bdc0fbe075db0cdd1497b555))

## [0.22.0](https://github.com/rgomids/axiom/compare/v0.21.2...v0.22.0) (2026-10-25)


### Features

* **skills:** clarify Project and Stage presentation (AXM-39) ([#343](https://github.com/rgomids/axiom/issues/343)) ([ecba149](https://github.com/rgomids/axiom/commit/ecba1496a357a5503f8e68d08a1d48a413a95089))


### Bug Fixes

* **delivery:** restore squash metadata of PR [#343](https://github.com/rgomids/axiom/issues/343) ([#350](https://github.com/rgomids/axiom/issues/350)) ([94a5b7b](https://github.com/rgomids/axiom/commit/94a5b7bbac58544617cc0853327aa22f1ee189a8))

## [0.21.2](https://github.com/rgomids/axiom/compare/v0.21.1...v0.21.2) (2026-10-24)


### Bug Fixes

* **release:** deliver installed docs via generation 2 release path ([#344](https://github.com/rgomids/axiom/issues/344)) ([#345](https://github.com/rgomids/axiom/issues/345)) ([08af192](https://github.com/rgomids/axiom/commit/08af192b6313ae2a56d8a0817af52109a958f943))
* **release:** remove obsolete supersession pin ([#347](https://github.com/rgomids/axiom/issues/347)) ([7c6fadf](https://github.com/rgomids/axiom/commit/7c6fadf714606ed5d9e79ed42dde7eae1b405ec8))

## [0.21.1](https://github.com/rgomids/axiom/compare/v0.21.0...v0.21.1) (2026-10-23)


### Bug Fixes

* **release:** pin verifier helper in native and upgrade acceptance ([#338](https://github.com/rgomids/axiom/issues/338)) ([0446680](https://github.com/rgomids/axiom/commit/0446680c3dd0190ffbf2490974decf2afb2eb0ca))
* **release:** supersede unpublished v0.21.0 explicitly ([#340](https://github.com/rgomids/axiom/issues/340)) ([8852e03](https://github.com/rgomids/axiom/commit/8852e03c420b3bc58fd630a4719f7930615cd57d))
* **release:** withdraw pending label of superseded Release PRs on start ([#341](https://github.com/rgomids/axiom/issues/341)) ([705c957](https://github.com/rgomids/axiom/commit/705c957e26ddf90f9887729c1d5fafc79514de58))
* restore native suite on hosted runners ([#334](https://github.com/rgomids/axiom/issues/334), [#335](https://github.com/rgomids/axiom/issues/335) regressions) ([#339](https://github.com/rgomids/axiom/issues/339)) ([cb47874](https://github.com/rgomids/axiom/commit/cb47874750de01f9ba90732a15776598786209d9))

## [0.21.0](https://github.com/rgomids/axiom/compare/v0.20.0...v0.21.0) (2026-10-22)


### Features

* **docs:** add installed documentation and trusted archive verifier ([#335](https://github.com/rgomids/axiom/issues/335)) ([2e53228](https://github.com/rgomids/axiom/commit/2e53228bfd27cff206c5c955f363bfff18fe745a))
* **workflow:** add qualified visual guidance and complete fallback (AXM-38) ([#336](https://github.com/rgomids/axiom/issues/336)) ([dc81ee7](https://github.com/rgomids/axiom/commit/dc81ee7e3ec24696e4ba1b1f188a3c0721892b04))


### Bug Fixes

* **ci:** parse current provenance in upgrade journeys ([#332](https://github.com/rgomids/axiom/issues/332)) ([67223dc](https://github.com/rgomids/axiom/commit/67223dcbd47b2b2b3068bf9112b7ea64781bb963))
* **release:** use preparation SHA for upgrade harness only ([#333](https://github.com/rgomids/axiom/issues/333)) ([de19d32](https://github.com/rgomids/axiom/commit/de19d3279b1c9cbd730ca8bb2ab2f098e1b76d12))

## [0.20.0](https://github.com/rgomids/axiom/compare/v0.19.0...v0.20.0) (2026-10-19)


### Features

* **cli:** separate canonical results, terminal output and host conversation ([#328](https://github.com/rgomids/axiom/issues/328)) ([bbee947](https://github.com/rgomids/axiom/commit/bbee9479586a7ffad1863f235ef5902df6fc427c))
* **project:** edit Runtime policy with exact authority and read-back ([#327](https://github.com/rgomids/axiom/issues/327)) ([000936e](https://github.com/rgomids/axiom/commit/000936e5de71169ff563b236bcf17c3cfabc146c))
* **project:** guide configuration with early feasibility preflight ([#329](https://github.com/rgomids/axiom/issues/329)) ([f9b2002](https://github.com/rgomids/axiom/commit/f9b2002d4a859ff53baf76166fae30097c5e2413))

## [0.19.0](https://github.com/rgomids/axiom/compare/v0.18.0...v0.19.0) (2026-10-18)


### Features

* **cli:** add operator diagnostics and bounded autonomy ([#325](https://github.com/rgomids/axiom/issues/325)) ([5b6bd0b](https://github.com/rgomids/axiom/commit/5b6bd0b354ec38794be33fd8847333bf5132049f))

## [0.18.0](https://github.com/rgomids/axiom/compare/v0.17.0...v0.18.0) (2026-10-17)


### Features

* **workflow:** deliver reviewed packets, exact publication and linked rework ([#323](https://github.com/rgomids/axiom/issues/323)) ([349f7c6](https://github.com/rgomids/axiom/commit/349f7c64d5519cde047eb6d9171ed68c575d68b3))

## [0.17.0](https://github.com/rgomids/axiom/compare/v0.16.0...v0.17.0) (2026-10-16)


### Features

* **capabilityproof:** read-only Evidence selection (AXM-21) ([#315](https://github.com/rgomids/axiom/issues/315)) ([ca105cc](https://github.com/rgomids/axiom/commit/ca105cc8fd8fbadb52eb74df5747b150f799ecab))
* **runtime:** implement local profile effort and workflow integration ([#310](https://github.com/rgomids/axiom/issues/310)) ([5e1c995](https://github.com/rgomids/axiom/commit/5e1c995ab57ed3fbd54e5b72288607140d031e7d))
* **workflow:** advance stage execution and capability proof ([#320](https://github.com/rgomids/axiom/issues/320)) ([eed4aac](https://github.com/rgomids/axiom/commit/eed4aace5c3d223f0588d14c21fcfc8ac06659ba))


### Bug Fixes

* **delivery:** restore squash metadata and validate merged commits ([#321](https://github.com/rgomids/axiom/issues/321)) ([9b8b30b](https://github.com/rgomids/axiom/commit/9b8b30b41e26cf07874ce4395a3cc87fc2e566cf))

## [0.16.0](https://github.com/rgomids/axiom/compare/v0.15.0...v0.16.0) (2026-10-11)


### Features

* **workflow:** complete dedicated workflow surface and acceptance ([#303](https://github.com/rgomids/axiom/issues/303)) ([#308](https://github.com/rgomids/axiom/issues/308)) ([abb87b7](https://github.com/rgomids/axiom/commit/abb87b76146333256f6dca7051153c5fac2b200b))

## [0.15.0](https://github.com/rgomids/axiom/compare/v0.14.0...v0.15.0) (2026-10-10)


### Features

* **workflow:** add read-only workflow stage plan operation ([#301](https://github.com/rgomids/axiom/issues/301)) ([0efab4b](https://github.com/rgomids/axiom/commit/0efab4b7cef42c60154868de9d32ad99c2235cf9))

## [0.14.0](https://github.com/rgomids/axiom/compare/v0.13.0...v0.14.0) (2026-10-10)


### Features

* **ci:** report coverage and differential code health ([#295](https://github.com/rgomids/axiom/issues/295)) ([d788fa0](https://github.com/rgomids/axiom/commit/d788fa057be7d6ce86e8af2250e21bd1545c5f3a))
* **workflow:** bind Work Item execution to immutable revisions ([#299](https://github.com/rgomids/axiom/issues/299)) ([328641f](https://github.com/rgomids/axiom/commit/328641f987bc05e918992712ff30b1adcd30c309))
* **workflow:** compile stages into execution graph proposals ([#297](https://github.com/rgomids/axiom/issues/297)) ([a6adb3c](https://github.com/rgomids/axiom/commit/a6adb3cbe283bd169c7583a45e0cd457b072e324))

## [0.13.0](https://github.com/rgomids/axiom/compare/v0.12.0...v0.13.0) (2026-10-09)


### Features

* **cli:** render human-first canonical results ([#232](https://github.com/rgomids/axiom/issues/232), AXM-11) ([#291](https://github.com/rgomids/axiom/issues/291)) ([2d7a7cd](https://github.com/rgomids/axiom/commit/2d7a7cdf24feb4312321e44755657d4e0b11b246))
* **windows:** add Server AMD64 support and native release acceptance ([#288](https://github.com/rgomids/axiom/issues/288)) ([fcf4f46](https://github.com/rgomids/axiom/commit/fcf4f46595122e3d3211f7c8edb4297c876c0d72))
* **workflow:** author and select immutable Project revisions ([#294](https://github.com/rgomids/axiom/issues/294)) ([4d008f7](https://github.com/rgomids/axiom/commit/4d008f78d3e68eaa3fe74025115daf86dffa12de))


### Bug Fixes

* **governance:** retire automatic GitHub status labels for Linear-owned backlog ([#290](https://github.com/rgomids/axiom/issues/290)) ([5a1c818](https://github.com/rgomids/axiom/commit/5a1c81886f6f37a471c4950d10d1d132c0b48500))

## [0.12.0](https://github.com/rgomids/axiom/compare/v0.11.0...v0.12.0) (2026-10-09)


### Features

* **cli:** add hierarchical help ([#133](https://github.com/rgomids/axiom/issues/133), AXM-10) ([#285](https://github.com/rgomids/axiom/issues/285)) ([fff9b0a](https://github.com/rgomids/axiom/commit/fff9b0a6ac6078a0ba671208619798f2160f7372))
* **runtime:** AXM-4 verify CLI subscription auth before dispatch ([#284](https://github.com/rgomids/axiom/issues/284)) ([9e6893b](https://github.com/rgomids/axiom/commit/9e6893b5022caa5bd7c663777f51fb5cfd8099e8))

## [0.11.0](https://github.com/rgomids/axiom/compare/v0.10.0...v0.11.0) (2026-10-09)


### ⚠ BREAKING CHANGES

* **runtime:** consolidate the canonical two-skill surface ([#279](https://github.com/rgomids/axiom/issues/279))

### Bug Fixes

* **runtime:** consolidate the canonical two-skill surface ([#279](https://github.com/rgomids/axiom/issues/279)) ([be16d76](https://github.com/rgomids/axiom/commit/be16d76a63427afcd82c17d66a827e364177c162))

## [0.10.0](https://github.com/rgomids/axiom/compare/v0.9.0...v0.10.0) (2026-10-08)


### Features

* **lifecycle:** complete MVP resource lifecycle ([#230](https://github.com/rgomids/axiom/issues/230)) ([#268](https://github.com/rgomids/axiom/issues/268)) ([bc624c5](https://github.com/rgomids/axiom/commit/bc624c5e1e7e2828b2c9b2f8c7e6bcbb6f6562ae))
* **workflow:** bind reviewed starts to validated Work Item targets ([#267](https://github.com/rgomids/axiom/issues/267)) ([ca7a339](https://github.com/rgomids/axiom/commit/ca7a3392a549c57793db0916a3aadc8b0d9c0e17))


### Bug Fixes

* **installer:** configure default Windows onboarding with approved repairs ([#266](https://github.com/rgomids/axiom/issues/266)) ([ce1450a](https://github.com/rgomids/axiom/commit/ce1450a7b0781e213092623d5abe1e684719f7fb))

## [0.9.0](https://github.com/rgomids/axiom/compare/v0.8.0...v0.9.0) (2026-10-08)


### Features

* **project:** resolve effective Project from default, session and explicit context ([#259](https://github.com/rgomids/axiom/issues/259)) ([9fb85ec](https://github.com/rgomids/axiom/commit/9fb85ec43c92bd351689410b69992ddba562cd88))
* **workflow:** expose explicit gate actions and automatic intake ([#247](https://github.com/rgomids/axiom/issues/247)) ([701b1a5](https://github.com/rgomids/axiom/commit/701b1a5799876f2c62afa5fce71d1b19b7701708))

## [0.8.0](https://github.com/rgomids/axiom/compare/v0.7.0...v0.8.0) (2026-10-07)


### Features

* **project:** bootstrap v3 context registry and operation readiness ([#257](https://github.com/rgomids/axiom/issues/257)) ([9436c9a](https://github.com/rgomids/axiom/commit/9436c9ad8fc0e44855240c206b56f8ce299f6da1))

## [0.7.0](https://github.com/rgomids/axiom/compare/v0.6.0...v0.7.0) (2026-10-07)


### ⚠ BREAKING CHANGES

* **project:** enforce explicit runtime and model policy ([#249](https://github.com/rgomids/axiom/issues/249))

### Features

* **project:** enforce explicit runtime and model policy ([#249](https://github.com/rgomids/axiom/issues/249)) ([b6c48d1](https://github.com/rgomids/axiom/commit/b6c48d19d77ec3dac74b890d03c5cfcccdfd186f))
* **runtime:** consolidate domain-oriented skill surfaces ([#252](https://github.com/rgomids/axiom/issues/252)) ([5e40e10](https://github.com/rgomids/axiom/commit/5e40e1071c6d982e6d32a9bb38a303a8b7c254b4))


### Reverts

* **ci:** withdraw stable release-candidate acceptance gate ([#250](https://github.com/rgomids/axiom/issues/250)) ([20cf386](https://github.com/rgomids/axiom/commit/20cf386d08dc389f3663745ec0dd3ee4e7d5d3a5))

## [0.6.0](https://github.com/rgomids/axiom/compare/v0.5.0...v0.6.0) (2026-10-07)


### Features

* **ci:** accept stable release candidates on prepared bytes ([#239](https://github.com/rgomids/axiom/issues/239)) ([072b798](https://github.com/rgomids/axiom/commit/072b7982f849630f6039b58d94a2b1ea4924a9c8))
* **ci:** add axiom-gate-evidence/v1 schema and upgrade-journey emitter ([#235](https://github.com/rgomids/axiom/issues/235)) ([9aa63e4](https://github.com/rgomids/axiom/commit/9aa63e4316d96303cfbdcc28466043b3b2d15e43))
* **ci:** prepared-set upgrade-journey harness ([07c9722](https://github.com/rgomids/axiom/commit/07c9722f193bf4de5ea9b6189cc4dfa6c7031e20))
* **cli:** expose skill arguments without workflow execution ([#221](https://github.com/rgomids/axiom/issues/221)) ([cfd688d](https://github.com/rgomids/axiom/commit/cfd688d8ec63aa9c4fc51777bd84d6445b519279))
* **work-item:** render generated Issues as concise native Markdown ([#246](https://github.com/rgomids/axiom/issues/246)) ([21bd37f](https://github.com/rgomids/axiom/commit/21bd37fc58397cb1cfcd49894915f8c4eb378fa9))


### Bug Fixes

* **site:** eliminate DOM XSS in language switching ([#240](https://github.com/rgomids/axiom/issues/240)) ([21d17a9](https://github.com/rgomids/axiom/commit/21d17a93fadfcb8784056310021f30dc80524bfd))

## [0.5.0](https://github.com/rgomids/axiom/compare/v0.4.2...v0.5.0) (2026-10-06)


### Features

* **workitem:** guide creation interviews from minimal intent ([#190](https://github.com/rgomids/axiom/issues/190)) ([e241b19](https://github.com/rgomids/axiom/commit/e241b1953005e9dc5d2c00a1a311dbf2389407fe))


### Bug Fixes

* **windows:** isolate installer scope and explain storage refusals ([#193](https://github.com/rgomids/axiom/issues/193)) ([4d34472](https://github.com/rgomids/axiom/commit/4d34472a24d31e1bdf7797e12d45e8ca657d36e1))

## [0.4.2](https://github.com/rgomids/axiom/compare/v0.4.1...v0.4.2) (2026-10-05)


### Bug Fixes

* **install:** run the RecognizedPOC transition and prove N -&gt; N+1 upgrades ([#153](https://github.com/rgomids/axiom/issues/153)) ([8a55bfb](https://github.com/rgomids/axiom/commit/8a55bfbef3a3efeee62c8ea52427380271efcda8))
* **runtime:** converge skill-set receipts across upgrades ([#186](https://github.com/rgomids/axiom/issues/186)) ([#187](https://github.com/rgomids/axiom/issues/187)) ([453144f](https://github.com/rgomids/axiom/commit/453144fdd46ae6b390cb04c8e57adc6636060d30))

## [0.4.1](https://github.com/rgomids/axiom/compare/v0.4.0...v0.4.1) (2026-10-04)


### Bug Fixes

* **compatibility:** accept every v1 state the stores write ([#172](https://github.com/rgomids/axiom/issues/172)) ([aa67e50](https://github.com/rgomids/axiom/commit/aa67e50fef92dae16c595e7fefb8d03e7b59cc2e))
* **compatibility:** upgrade v1 state beside preserved POC history ([#173](https://github.com/rgomids/axiom/issues/173)) ([d6c4d79](https://github.com/rgomids/axiom/commit/d6c4d79cf9704dd58deb11acd6ba6cdb76d492b0))
* **install:** remove OS-version gates from host eligibility ([#184](https://github.com/rgomids/axiom/issues/184)) ([7cc4328](https://github.com/rgomids/axiom/commit/7cc432888bafce0e9b57be45b1449e8130141f4b))

## [0.4.0](https://github.com/rgomids/axiom/compare/v0.3.0...v0.4.0) (2026-10-03)


### Features

* add native Windows support and PowerShell installation ([#149](https://github.com/rgomids/axiom/issues/149)) ([4dbdba2](https://github.com/rgomids/axiom/commit/4dbdba2a43844aa615f340e79b829956ee5880f4))
* **workitem:** classify drafts and apply reviewed labels ([#165](https://github.com/rgomids/axiom/issues/165)) ([42f30cd](https://github.com/rgomids/axiom/commit/42f30cd6eeae8d684af04f0dab46fa4018d39823))


### Bug Fixes

* **ci:** restore delivery sync and pinned recovery checks ([#170](https://github.com/rgomids/axiom/issues/170)) ([58dcc39](https://github.com/rgomids/axiom/commit/58dcc3908fb607925fc2d9f1dee69d0243efe0ec))
* **release:** pin explicit repair of published recovery ([#167](https://github.com/rgomids/axiom/issues/167)) ([33d1220](https://github.com/rgomids/axiom/commit/33d1220e14c55c2291d75e50122e23152b702031))
* **release:** recover immutable source with pinned delivery corrections ([#163](https://github.com/rgomids/axiom/issues/163)) ([db8ed3a](https://github.com/rgomids/axiom/commit/db8ed3afc0538171552870712f8f97562feda016))
* **release:** use protected publication credential ([#166](https://github.com/rgomids/axiom/issues/166)) ([cf0e408](https://github.com/rgomids/axiom/commit/cf0e40886151175d8d75301c91e82c79223cbf32))

## [0.3.0](https://github.com/rgomids/axiom/compare/v0.2.1...v0.3.0) (2026-10-02)


### Features

* **site:** add bootstrap landing page ([#158](https://github.com/rgomids/axiom/issues/158)) ([30deb51](https://github.com/rgomids/axiom/commit/30deb513dfaaa8ec93e224efee76981a33a05bad))


### Bug Fixes

* **ci:** pin Pages artifact upload action ([#159](https://github.com/rgomids/axiom/issues/159)) ([142618f](https://github.com/rgomids/axiom/commit/142618fb385691172d48de18d508b3e55a1f9c54))
* **install:** resolve forward-transition policy (I153-T01) ([#161](https://github.com/rgomids/axiom/issues/161)) ([90cfcdd](https://github.com/rgomids/axiom/commit/90cfcdd6d3df9f1bdc6049c3f825c2f67b7e3025))

## [0.2.1](https://github.com/rgomids/axiom/compare/v0.2.0...v0.2.1) (2026-10-01)


### Bug Fixes

* **delivery:** revalidate close event before reopening Issue ([#155](https://github.com/rgomids/axiom/issues/155)) ([d93fa76](https://github.com/rgomids/axiom/commit/d93fa76672e881b886340c990e886a3c6cd412f6))

## [0.2.0](https://github.com/rgomids/axiom/compare/v0.1.2...v0.2.0) (2026-10-01)


### Features

* **project:** list configured projects ([#143](https://github.com/rgomids/axiom/issues/143)) ([f04dbf3](https://github.com/rgomids/axiom/commit/f04dbf38db4cb609256ede47e5fbcbe7a16c6487))
* **project:** zero-write EDIT preview and CREATE collision (I132-T01) ([#145](https://github.com/rgomids/axiom/issues/145)) ([d7b8a70](https://github.com/rgomids/axiom/commit/d7b8a706b2e8eb8f649936de8c2aad5b2e013be3))


### Bug Fixes

* **work-items:** resolve portable Project from recorded SourceLocation ([#147](https://github.com/rgomids/axiom/issues/147)) ([#148](https://github.com/rgomids/axiom/issues/148)) ([fc6cdf4](https://github.com/rgomids/axiom/commit/fc6cdf4749943df93ec4d91c473fe5152f4bc186))

## [0.1.2](https://github.com/rgomids/axiom/compare/v0.1.1...v0.1.2) (2026-09-30)


### Bug Fixes

* **release:** keep draft identity and fail closed on orphan releases ([#123](https://github.com/rgomids/axiom/issues/123)) ([859969a](https://github.com/rgomids/axiom/commit/859969a07f3807822580431a05b6c78b07691fb1))
* **workflow:** record selected Runtime and bootstrap first projection (S9 dogfood) ([#120](https://github.com/rgomids/axiom/issues/120)) ([7045388](https://github.com/rgomids/axiom/commit/7045388d8d95e40b593185c528383f26564cca9e))

## [0.1.1](https://github.com/rgomids/axiom/compare/v0.1.0...v0.1.1) (2026-09-29)


### Bug Fixes

* **install:** accept any Linux distribution on amd64/arm64 ([#112](https://github.com/rgomids/axiom/issues/112)) ([6994a80](https://github.com/rgomids/axiom/commit/6994a807201b045bc93946a21846995a98c0fa70))

## 0.1.0 (2026-09-28)


### Bug Fixes

* **release:** handle failed Release Please output safely ([#109](https://github.com/rgomids/axiom/issues/109)) ([ad903b9](https://github.com/rgomids/axiom/commit/ad903b96b0220ce866b4362af32fdcb877f1e704))
* **release:** skip CI dispatch when no Release PR exists ([#108](https://github.com/rgomids/axiom/issues/108)) ([320abcf](https://github.com/rgomids/axiom/commit/320abcf9e58d07bd91fe2772e7d8b2829da7639c))

## [2026-09-28]

- ci/release: adopt GitHub Flow with a release-gated `main`. `ci.yml`
  (formerly the POC verification workflow) runs on every PR and push to
  `main` with stable required checks `verify (linux)`, `verify (macos)` and
  `release-contract`. Release Please maintains the Release PR
  (`CHANGELOG.md`, `.release-please-manifest.json`) and never tags or
  releases. `publish-release.yml` is the only publication path: manual
  dispatch from `main`, protected `release` environment, re-verification of
  the prepared set, draft, asset read-back, single publication (RC prerelease, stable `latest` only
  when highest) and convergent reruns. Publication has two phases: the
  prepare workflow (`release-artifacts.yml`) builds and verifies the exact
  set, `release.sh` prints its publication envelope, a human authorizes that
  envelope digest, and `publish-release.yml` publishes the same prepared bytes
  only if its recomputed envelope matches; it never rebuilds. New
  `scripts/release-preflight.sh`, `verify-prepared-release.sh`,
  `release-notes.sh`, `publish-release.sh`, `release.sh` and
  `test-release-flow.sh`; maintainer skill `$axiom-release`; `CODEOWNERS`
  and versioned ruleset desired state. Repository settings changes are
  documented, not applied, and nothing was published.
- fix (S9/T40, finding F6): every Runtime installer now recognizes the skill
  sets Axiom published through the shared Runtime integration as Axiom-owned.
  After `axiom upgrade` changes the skill text (which it publishes only to the
  Codex root), the next `axiom first-run` converges Claude from the earlier
  Axiom revision instead of failing with `claude_skill_conflict`, and refreshes
  both receipts. Ownership still rests on exact known digests and receipts:
  modified, foreign or ambiguous skills, older Codex-only revisions in a Claude
  root, and any skill beside an unrecognized receipt are refused unchanged.
  The partial `axiom upgrade` next action now names `axiom first-run`.
- fix (S9/T39, finding F9): the release installer and the owned upgrade accept
  a pre-existing `--bin-dir` that is a real, user-owned directory without group
  or other write and without extended ACL, so a usual `0755` `~/.local/bin` no
  longer refuses the default remote install. Group/other-writable, symlinked,
  foreign-owned or ACL-bearing directories are still refused; the receipt
  directory stays `0700`, and the published binary and receipt stay `0700` and
  `0600`.
- implementation (S9/T40): `axiom first-run` is now the idempotent Runtime
  bootstrap. It finds Codex and Claude only by resolving `codex`/`claude` on
  `PATH` (never running them), installs or upgrades Axiom's user-global skills
  for each one found, and reports every supported Runtime; no Runtime is
  success, and any detected Runtime that cannot be configured makes the run fail
  while keeping the others' results. Claude skills go to
  `<CLAUDE_CONFIG_DIR or ~/.claude>/skills/<skill>/SKILL.md` with a receipt that
  records the Runtime, root and skill digests, under the same fail-closed
  ownership as Codex. New
  `axiom runtime claude install|status`. The shared skill text is now
  Runtime-neutral; the previous Codex revision stays recognized as owned.
  Executable-only discovery, exit codes and partial-success retention are
  implementation behavior recorded in S9 Evidence, not Specification rules.
- fix (S9/T40): a Runtime's user-global skill root is accepted when it is a
  real, user-owned directory that group and other cannot write and that has no
  extended ACL, so the common Runtime-created `0755` roots
  (`~/.claude/skills`, `~/.agents/skills`) are configured instead of failing
  first-run. Group/other-writable roots still fail closed; everything Axiom
  creates under the root stays `0700`/`0600`.
- implementation (S9/T37): the canonical public executable is `axiom`. Release
  archives, `MANIFEST.sha256`, the release installer, the owned upgrade path,
  and the source installer publish `axiom` (receipts, destinations and staging
  names follow). Help, recovery/compatibility/upgrade diagnostics, and the five
  Codex skills invoke `axiom`; the previous skill digests and skill-set receipt
  stay recognized as owned so existing skill installs upgrade. Internal Lingo
  packages, `cmd/lingo`, `LINGO_*` variables and state roots are unchanged. A
  prior `lingo` executable or pre-`axiom` release receipt is preserved, not
  migrated.
- implementation (S9/T39): `scripts/install.sh` remote bootstrap installs a
  published release without checkout or build: latest stable by default (never
  an RC), `--channel stable`, or an exact `--version vX.Y.Z[-rc.N]`; the two
  selectors are mutually exclusive. It detects the exact supported row,
  verifies the archive against the release `SHA256SUMS` before reading it,
  checks bundle metadata, and runs the bundle's release installer. Release
  candidates are selected only by exact `--version vX.Y.Z-rc.N` (FR-064);
  there is no RC channel, and `--channel rc` is an input error with no effect.
- implementation (S9/T39): `install-release.sh` converges an older owned
  installation through the verified candidate's protected `axiom upgrade`
  (preview, exact digest, apply), refuses downgrade and divergent same
  version, and resumes only an interrupted owned upgrade of the same archive.
- fix: a refused concurrent `install-release.sh` no longer removes the lock of
  the running installer, and lock-free refusals (unsafe roots, binary without
  receipt) happen before any directory is created.
- implementation (S9/T38): manually dispatched `Release artifacts` workflow
  prepares the complete macOS 27/arm64, Ubuntu 26.04/amd64 and Ubuntu
  26.04/arm64 set from one exact clean revision and one tag
  (`vX.Y.Z` or `vX.Y.Z-rc.N`, recorded as version `X.Y.Z[-rc.N]`), verifies it
  with `scripts/verify-release-artifacts.sh`, and retains the files plus
  Evidence as a workflow artifact. Read-only token; no tag, release,
  prerelease, `latest` or repository effect. Not native acceptance.
  `scripts/test-release-pipeline.sh` covers the contract.
- fix: `build-release-archives.sh` builds from its own checkout instead of the
  caller's working directory.
- fix: `install-release.sh` read owner, mode and link count with
  `stat -f ... || stat -c ...`; GNU `stat -f` reports filesystem status, so
  every Linux install was refused as unsafe. The syntax is now chosen by
  kernel. Found while exercising the Ubuntu 26.04/amd64 row in an isolated
  mount namespace; native Ubuntu Evidence remains a T24 obligation.
- docs: reconcile the Issue #81 S9 release-selection and version policy into
  Specification 004 FR-064/FR-065, AC-44/AC-46/AC-48, Plan §13 and Tasks
  T39/T23–T25: stable `vX.Y.Z` and RC `vX.Y.Z-rc.N` tags; latest stable by
  default and `--channel stable` without RC fallback; exact `--version` pins;
  release candidates selected only by exact version; mutually exclusive
  selectors; no automatic downgrade; T24 pins the exact RC. No implementation,
  release or acceptance authority is implied.

## [2026-09-27]

- implementation: add read-only `lingo runtime profile validate`, with strict
  argument rejection and sanitized invalid/missing-state failures.
- evidence: record the native Codex + Claude T36 graph, canonical coordination
  and concrete integration; S8 is ready for human review on the local candidate.
  Human acceptance and S9/release authority remain separate.

- fix: structured coordination can publish its first record on a clean local
  installation. Missing store directories are treated as an empty stream;
  unsafe directories still fail closed.

- docs: expand MVP S9 from release-candidate validation alone into productization,
  distribution, Runtime bootstrap and final acceptance. Record the public
  `axiom` CLI contract, automated supported-platform release artifacts, stable
  idempotent remote installation with protected owned upgrade, Codex + Claude
  first-run bootstrap, and Axiom self-dogfooding before historical T23–T25.
- docs: propose T37–T40 ahead of T23–T25 while preserving historical Task IDs and
  keeping S9 implementation, Runtime/Provider effects, release publication and
  final MVP acceptance separately gated.

## [2026-09-26]

- implementation: explicit Evidence retirement (HD-S7-T18). `lingo artifact
  retire` previews, then with exact authority publishes
  `artifacts/v1/retirements/<id>.json`, which is separate from metadata v1.
  Cleanup makes Evidence eligible 365 days after a valid retirement bound to
  the exact revision. Referenced, stale, corrupt, or missing retirements
  preserve Evidence, and a re-reference supersedes the retirement.
- docs: close S7 technically. T22 is complete under the revised S7 scope
  (HD-S7-T22). The Ubuntu 26.04 native rows were not executed; they are
  deferred to the T24 clean-environment RC acceptance matrix and remain
  mandatory there.
- implementation: `lingo upgrade` publishes the candidate's verified Codex skill
  files after the binary and receipt. Each file needs an expected digest,
  owned content, and the skill-set lock, and takes part in preview, authority,
  the ledger, interruption, and resume. When skill files change, the
  skill-set receipt is left for the upgraded binary and reported as
  `refresh_required`.
- governance: Codex and Claude are both maintainer runtimes. `AGENTS.md`
  stays the single agent policy; the only allowed runtime bootstrap is a root
  `CLAUDE.md` containing exactly `@AGENTS.md`, enforced by
  `scripts/check-claude-bootstrap.sh`. This is not S8 product multi-runtime
  orchestration.
- fix: the S7 native suite no longer aborts on a clean checkout under macOS
  bash 3.2, and asserts the runtime status result correctly.

- implementation: deliver authorized MVP S7 (T16–T22) maintenance paths:
  read-only `compatibility inspect`; separately authorized POC `compatibility
  backup` and portable `compatibility export`; reference-aware `artifact
  cleanup`; guided `recovery inspect|apply`; and owned `upgrade` with ordered,
  individually confirmed binary/receipt effects and resumable partial state.
- implementation: classify persisted state with the real v1 decoders and a
  frozen `v0.1.0-poc.1` workflow signature; fixtures are produced by the
  historical tag binary via `scripts/generate-poc-fixture.sh`.
- fix: recognize the `v0.1.0-poc.1` `axiom-work-item-create` skill as a known
  legacy Axiom skill; its digest was omitted when the skill changed in S3.
- fix: build release archives with `COPYFILE_DISABLE=1` so macOS `tar` does not
  embed AppleDouble `._*` entries that are absent from `MANIFEST.sha256`.
- security: every maintenance mutation requires the exact current preview
  digest; uncertain, mixed, unsafe, or contradictory state is preserved; the
  inventory never opens non-regular files; Evidence artifacts are not
  age-eligible without a recorded retirement time.
- test: add S7 compatibility, transfer, cleanup, recovery, upgrade, black-box,
  `scripts/test-s7-security.sh`, and `scripts/test-s7-native.sh` coverage.

## [2026-09-24]

- implementation: deliver authorized MVP S6 (T26–T29) with a ten-stage Work
  Item lifecycle derived from canonical Execution gates and revisioned local
  facts, without persisting a second state machine.
- implementation: extend exact GitHub projection with one lifecycle label,
  independent bounded flags, reference-first history, strict drift detection,
  and legacy S4-label recognition while preserving foreign content.
- implementation: add the strict provider-neutral `work-item-metadata` policy
  contract, deterministic resolution and adapter-owned GitHub effect previews;
  add read-only missing-local-state classification and exact ADR-0007 generation
  recovery plans without synthesizing Execution truth.
- security: require exact revisions, validated references, explicit local fact
  authority, digest-bound Provider previews, and fresh exact recovery authority;
  Provider, Repository, CI, merge, review, and Issue state grant no workflow or
  human-acceptance authority.
- test: add lifecycle/fact/flag/drift, metadata schema/precedence/capability,
  reconciliation, adapter, CLI, black-box, and backward-compatibility coverage.

- fix: enforce long-form flags uniformly across Project, Work Item create, and
  existing strict selector parsers; preserve repeatable configuration repositories
  and return canonical selector failures before prompts or application dispatch.

- fix: preserve operation-specific `setup`, `project`, `draft`, `selection`,
  `workItem`, `workflow`, and `projection` payloads separately from canonical
  completion in installed Codex skills; restore the resolved Project payload in
  `project show` without allowing nested data to synthesize canonical fields.

## [2026-09-23]

- fix: require installed Codex skills to copy only canonical top-level completion
  fields, omit absent fields, and never reinterpret operation payloads as
  `details`; preserve controlled upgrade from the prior Axiom-owned v2 digests.
- fix: reject unsupported single-hyphen selector flags before Go `flag.FlagSet`
  parsing so duplicate or mixed `-project`/`--project` and `-execution` forms
  cannot silently overwrite prior values or reach application/store/Provider code.
- test: prove the seven canonical completion statuses preserve result, applicable
  references/next/details, and provenance from central completion through CLI JSON
  to the Codex-facing contract; add an ambiguous Project-slug fixture with zero
  portable, local, Provider, or Runtime effects.
- implementation: add the authorized MVP S5 strict selector path for exact
  Project UUID/slug, Project-scoped Repository, canonical GitHub Work Item, and
  applicable Execution identity without CWD/Git/Provider/Runtime fallback.
- implementation: evolve the five installed Codex skills to skill set v2 and
  binary compatibility v2 as thin `lingo --json` adapters over canonical
  completion, provenance, authorship, detail-reference, and authority semantics.
- security: reject unknown, duplicate, conflicting, malformed, and shell-like
  selector input before application dispatch; exact Work Item and Execution
  references are revalidated against protected local state before any operation.
- test: add missing-only/zero-question prompt counts, UUID/slug equivalence,
  Repository/Work Item/Execution scoping, unrelated-CWD black-box, zero-effect
  failure ledger, detail-reference rendering, skill compatibility, and bounded
  real Codex Runtime observations using isolated roots and no Provider mutation.
- evidence: record S5 deterministic and real Runtime Evidence without claiming
  human acceptance, Provider authority, release readiness, or S6 authority.

- implementation: complete the deterministic implementation scope of authorized
  MVP S4 (T10–T13) with a closed bounded machine-local Execution record, exact
  revision transitions, interruption/resume, validated artifact/Evidence
  references, and local-only completion truth.
- implementation: add preview-digest-bound GitHub stage/comment projection with
  stable per-revision keys, Axiom-owned label replacement, non-Axiom preservation,
  bounded reinspection, intended/confirmed effect bookkeeping, and reconcile-first
  ambiguity handling; GitHub Issue closure is not part of workflow completion.
- test: add application, protected-store, F0–F8, two-process barrier/crash,
  GitHub adapter, CLI black-box, and installed-binary dogfood coverage for one
  winning revision, stale authority, replay, Provider failures, no duplicate
  comment, and truthful partial outcomes.
- evidence: record deterministic S4 Evidence. The required bounded real-provider
  projection observation remains behind separate exact human authority; no human
  acceptance or S5+ authority is inferred.
- fix: bind projection authority to exact Provider/resource and observed Issue
  identity, URL, state, labels, and comment presence so external Issue-state
  changes invalidate stale authority before Provider effects.
- fix: reconcile previously intended Provider effects into the local
  Intended/Confirmed ledger before planning new mutations, allowing a confirmed
  effect plus bookkeeping failure to converge without duplicate mutation.

- fix: reserve a protected durable create-attempt fence before GitHub POST;
  ambiguous or unknown outcomes now remain reconciliation-only across process
  restarts, preventing automatic duplicate creation.
- fix: key new local Work Item records by provider, resource, and external ID
  while retaining exact validated reads and updates for legacy v1 records;
  unqualified same-number collisions fail closed.
- docs: reconcile T08/T09 and S3 status with the completed bounded real-provider
  observation while preserving current human-review, human-acceptance, and
  T10/S4+ gates.

## [2026-09-22]

- implementation: complete the deterministic implementation scope of the
  authorized MVP S3 boundary (T08–T09) with a
  provider-neutral, authorship-preserving Intent draft; deterministic missing-field
  interview; reviewed digest; exact GitHub create/select authority; and generic
  protected local Work Item linkage.
- security: keep draft preview read-only, reject bounded secret/control/oversized
  input before effects, pass untrusted Issue content through JSON stdin, bound
  provider time/output, validate exact GitHub identity/state, and reconcile by
  correlation before every retry boundary to prevent blind duplicate creation.
- test: add unit, adapter, integration, CLI, and executable black-box coverage for
  question minimization, cancellation/denial, provenance, metacharacters, stale
  local revision, timeout/output/rate-limit/ambiguous responses, duplicate
  prevention, truthful confirmed-provider/local-failure partial results, and the
  bounded installed-binary dogfood journey through the reviewed S3 draft.
- fix: preserve the existing Work Item `formatVersion: 1` wire identity while
  mapping it to provider-neutral domain fields; reject providers and external IDs
  that the GitHub-specific v1 adapter cannot represent before writing.
- fix: classify GitHub adapter failures from bounded `gh api --include` HTTP
  metadata: authentication and deterministic 4xx failures are non-retryable,
  rate limits and 5xx failures are explicit retry boundaries, and unknown CLI
  failures fail closed without retry.
- evidence: complete the mandatory bounded T09 real-provider observation under
  exact per-run authority with one GitHub Issue create and one protected local
  Work Item link; this does not imply human acceptance.
- docs: make the repository agent an explicit contributor governed by the
  canonical contribution workflow and Pull Request template.
- docs: establish the English README as the stable canonical landing page, add
  a complete Brazilian Portuguese translation, require same-change
  reconciliation, and validate reciprocal language navigation.
- research: consolidate the completed Spec-Kit experiment findings in Axiom
  Notion discovery and retire the temporary versioned experiment without
  changing ADR-0002 or erasing legitimate historical references.
- fix: make the distributed `darwin && !cgo` binary inspect extended ACL state
  through the open file descriptor, preserving fail-closed volume-capability,
  ownership, permission, type, symlink, and hard-link checks for Codex skills
  and Project state.
- test: execute first run, five-skill install, ready status, equivalent reinstall,
  manifest-digest checks, private mode/ACL checks, and foreign-content refusal
  through the installed binary extracted from the native macOS archive.

## [2026-09-21]

- fix: validate the complete S2 release row against exact macOS 27.0 or Ubuntu
  26.04 host facts, record and preserve `installedAt` in the closed installation
  receipt, and keep equivalent reinstall idempotent.
- security: reject permissive modes and extended ACLs on existing install and
  Codex skill roots; replace the removable Codex lock directory with a private,
  schema-checked advisory lock that distinguishes active concurrency from a
  safely resumable lock released by process death and preserves ambiguous state
  as `recovery_required`.
- test: add exact-version/distro rejection, unsafe root/ACL, closed receipt,
  installation-time preservation, active cross-process lock, real `SIGKILL`,
  abandoned-lock resume, and ambiguous-lock preservation coverage. Scope remains
  S2 T04–T07; no S3+ behavior or release publication was added.

- implementation: complete the authorized MVP S2 boundary (T04–T07) with
  checksummed exact-version archives for the three approved target rows, owned
  local installation, a closed five-skill Codex manifest, explicit first-run
  compatibility, read-only Project setup preview, and digest-bound portable/local
  publication.
- security: refuse checksum, platform, ownership, link, type, stale-authority,
  repository-replacement, concurrent-publication, and foreign-content conflicts;
  preserve confirmed binary or portable effects as truthful partial state without
  shell-profile, Git, Provider, Repository, or ambient-CWD mutation.
- test: add archive/install interruption and recovery cases, skill compatibility
  and partial-resume matrices, guided/full-input equivalence, capability blocking,
  multi-Repository separation, two-process setup concurrency, unrelated-CWD
  resolution, and S2 Evidence. Native target execution remains explicitly deferred
  to T22/T24; S3–S7 remain unauthorized.

- implementation: complete the authorized remainder of MVP S1 with closed,
  bounded machine-local Markdown detail artifacts, opaque identity/correlation,
  digest-checked create/read, explicit capacity failure without eviction, and
  completion-aware required/optional artifact materialization.
- security: add the shared protected local publication state machine with fixed
  broad-to-narrow process coordination, expected byte revisions, private staging,
  versioned recovery markers, protected old-or-new commit points, F0–F8 fault
  classification, and fail-closed readers for artifact, Work Item, workflow,
  Project, and installation state.
- test: add codec/sanitization/limit/capacity/link/type/permission/digest cases,
  stale-authority and old/new matrices, deterministic F0–F8 injection,
  multi-process barrier/crash coverage, and S1 regression Evidence. No S2 work,
  Provider mutation, Git remote mutation, Runtime installation, or release work.
- fix: preserve reconciliable Work Item selection by loading the observed local
  revision before update, keep first selection on the protected create path, and
  expand per-store T03 Evidence with explicit F0–F8 applicability and tests.
- fix: restore strict create-conflict semantics in the shared protected file
  publisher so repeated workflow start loads the existing lineage and reports
  `workflow_already_started`; keep operation-specific idempotency in owning
  stores instead of the publication primitive.

## [2026-09-20]

- implementation: complete explicitly authorized Specification 004 T01 only with
  central immutable completion/provenance contracts, seven closed terminal
  statuses, six semantic result fields, bounded equivalent human/JSON renderers,
  truthful release/development/dirty/unavailable build identity, and canonical
  `version`, `project validate`, and `project show` read-only surfaces.
- test: add status/effect and provenance matrices, golden human/JSON output,
  renderer-failure confirmed-effect preservation, authorship sentinels, output
  bounds, build-flag black-box cases, zero-mutation read-only ledgers, and static
  dependency/renderer checks. T01 Evidence is produced; human acceptance remains
  pending and T02–T25 remain unauthorized.

- approval: record the explicit PR #72 human decision approving the corrected
  final Specification 004 DAG of 25 Tasks as reconciled with the approved Plan.
  The decision concludes the Tasks phase only; implementation, T01 or any other
  Task, Provider mutation, prerelease publication and release remain
  unauthorized.

- planning: decompose the approved Specification 004 Plan into 25 proposed
  vertical Tasks across S1–S7, with an explicit acyclic dependency graph,
  FR-001–FR-037, AC-01–AC-24, security/NFR, SEC-001–SEC-005, HD-1–HD-4 and
  ADR-0001–ADR-0008 ownership, task-level authority/side-effect/recovery rules,
  and future native RC Evidence. The corrected final artifact was approved in
  PR #72; implementation, Provider mutation, prerelease publication and release
  remain unauthorized.

- approval: record the explicit PR #71 human decision accepting ADR-0007 and ADR-0008 and approving the Specification 004 Plan. Authorize the Tasks phase only; implementation, Provider mutation, migration execution, installer/release publication and final MVP acceptance remain unauthorized. Windows support remains a future roadmap follow-up and does not change the current MVP support matrix.

- architecture: propose ADR-0007 for one shared logical local publication and
  recovery protocol, including deterministic coordination, private preparation,
  protected publication, prior/new complete generations, commit truth and
  fail-closed readers. Keep ADR-0005 as the threat-model authority and leave
  syscalls, filenames, layouts, libraries and Go packages to implementation.
- architecture: propose ADR-0008 for the minimal versioned machine-local Execution
  record required by the bounded sequential MVP workflow. Preserve Execution !=
  Agent, local workflow authority, Provider projection separation and the open
  future general Execution graph. Both new ADRs await explicit human review.
- planning: refresh the versioned release matrix from official sources to macOS
  27.0/arm64 and Ubuntu 26.04 LTS/amd64+arm64; separate supported product targets
  from current GitHub-hosted CI availability. Record initial quota/retention
  rationale, capacity-exhaustion outcomes and dogfooding review obligations without
  claiming benchmark Evidence. Plan remains ready for human review and blocked
  from approval/Tasks while ADR-0007/0008 are Proposed.

- planning: add the Specification 004 implementation Plan after PR #70 resolved
  the architecture gate; define vertical delivery slices, GitHub projection,
  Runtime selectors, canonical completion/provenance, machine-local artifact
  layout and retention, bounded APFS/ext4 publication/recovery, clean-v1
  install/upgrade compatibility, RC acceptance, and complete FR/security/AC
  traceability. Plan ready for human review; no Tasks, implementation, Provider
  mutation, migration, or release authorized.

- architecture: accept ADR-0005 directly from Specification 004 HD-3, defining the bounded local filesystem threat model: exact authorized-target confinement, supported traversal/link/replacement protection, process concurrency, deterministic injected faults, complete canonical state, fail-closed uncertainty, restrictive local metadata and guided recovery remain required; malicious same-UID arbitrary interleavings, physical power loss and physical-media durability are explicit unsupported guarantees.
- architecture: accept ADR-0006 directly from Specification 004 HD-2, defining one Axiom-owned machine-local detail-artifact boundary with stable identity, Execution-first/pre-Execution correlation, Evidence references, purpose-based retention and explicit reference-aware safe cleanup; no operation-attempt entity, layout, package or retention duration is selected.
- reconciliation: record H13 and align Specification 002 SEC-003/SEC-005, affected acceptance criteria, Plan, Tasks, conceptual model, indexes, roadmap and historical POC Evidence with HD-3 while preserving the original approval/Evidence history. No Specification 004 Plan, Tasks, implementation, migration, installer or release work started.

- specification: draft Specification 004 for human review, consolidating the MVP
  clean-environment journey, Project/Work Item UX, workflow visibility, Runtime
  selectors, completion output, detailed artifacts, provenance, persistence and
  compatibility, onboarding, acceptance Evidence, explicit non-goals, and four
  human decisions; record HD-1 through HD-4 as checksummed macOS/Linux binary
  distribution, durable machine-local detail artifacts, a bounded threat model
  requiring Specification 002/security/architecture reconciliation before Plan,
  and clean v1 compatibility without automatic POC migration. Record explicit
  human approval of Specification 004 on 2026-09-20; authorize only the required
  HD-3 Specification 002/security/architecture reconciliation and ADR preparation.
  Plan, Tasks, implementation, and release remain gated.

- acceptance: record explicit human acceptance of the merged E2E Codex POC; close #21/#30/#40, preserve #19/#20 as known proof gaps, and capture MVP follow-ups #54–#57 for guided Project setup, Intent-driven Work Item creation, provider-visible workflow progress and argument-driven Runtime skills.
- reconciliation: close the historical POC validation card #53 and POC-scoped #19/#20 after acceptance without claiming their residual proof gaps are solved; carry persistence/recovery hardening into future MVP specification instead of leaving stale POC work open.

- fix: make source installation report deterministic PATH setup guidance without shell-profile mutation, mark dirty-checkout builds in installer/version metadata, and preserve confirmed GitHub Issue identity/state through post-provider Work Item or workflow persistence failures.

## [2026-09-19]

- specification: approve the complete E2E Codex POC journey, implementation plan and #31–#40 task mapping; preserve existing Axiom/Lingo, Project/Repository and portable/local boundaries. Record the supported standalone Codex `$axiom-<skill>` mapping because literal colon names fail the current hyphen-case skill contract; final human acceptance remains separate.

- feature: add a source-checkout Axiom installer that publishes Lingo to an explicit user PATH directory, records checksum ownership, supports safe idempotent reruns, refuses modified/unowned destinations, and exposes build source/revision through `lingo version`.

- feature: add the Codex Runtime bootstrap with five validated user-global `$axiom-*` skills, exact status inspection, idempotent install, conflict/symlink protection and attempt-local rollback. Skills remain thin Lingo entrypoints; no Project or workflow rules are duplicated.

- feature: resolve installed Projects by UUID or slug from protected local state independently of caller CWD; preserve multiple repository bindings and fail explicitly for ambiguous selectors, missing sources, moved repositories and invalid local records.

- feature: configure a complete Project through guided or argument-driven Lingo, publish repository keys in portable intent and absolute working-copy paths only in strict local state, then resolve immediately from any CWD. Preserve separate portable/local commit truth on post-commit failure.

- feature: add bounded GitHub Work Item create/select/show/comment/complete capabilities behind provider-neutral ports, explicit external mutation authority, exact provider-reference validation, protected local linkage and bounded `git`/`gh` transports.

- feature: add the persistent sequential Axiom delivery workflow with fixed Specification-through-Reconciliation gates, repository-anchored artifact digests, inspectable interruption/resume, and explicitly authorized Work Item completion.

- feature: complete equivalent Lingo/Codex entrypoints with a real `project show` command, default human output, explicit typed `--json` payloads, command/skill help, exact thin-skill command templates and controlled upgrades of known prior Axiom skill content.

- test: expand `dogfood-poc.sh` into the complete isolated install, global-skill, unrelated-CWD Project, GitHub Work Item, interruption/resume, Evidence, reconciliation and completion journey; record a real user-global Codex discovery run for #39.

- docs: reconcile README, architecture, setup, roadmap, Specifications and final POC report to the delivered Codex/GitHub/sequential-workflow scope; preserve #19/#20 proof gaps and explicit human acceptance for #21/#30/#40.

## [2026-09-18]

- docs: reconcile Specification 002 and Plan scope for the POC-only Linux/macOS verification workflow; classify its runs as acceptance Evidence, not product CI or release automation. Preserve #19–#21, #14 and SEC-003 human gates.

- fix: check complete private-file writes, staged-file bytes/link count, opened directory identity and platform ACLs before one-file publication; add controlled storage-fault, process-conflict, writer-conflict, ACL and replacement-race regressions. Run POC tests and dogfooding on macOS/Linux in GitHub Actions; document manual recovery and remaining fault/race proof gaps without declaring acceptance.

- fix: anchor minimal POC filesystem operations to private directory handles, reject symlink/hard-link targets, publish create/install without replacement, keep validate read-only, and report interrupted attempts through durable markers as recovery-required. Add process crash-boundary and executable black-box tests plus reproducible dogfooding Evidence; Linux fault proof and human acceptance remain open.

- fix: honor cancellation observed immediately before update/install publication; clear the owned attempt marker and preserve the prior manifest or absent local record. Add deterministic pre-commit cancellation regressions.

- fix: align Lingo's default machine-local root with native macOS Application Support and Linux XDG state directories; reject invalid explicit root overrides. Reconcile Specification 002's POC delivery status while #19–#21 and human acceptance remain pending.

- feature: add the initial local Lingo POC lifecycle: `project init`, `validate`, `reopen`, and explicit name `update` for a minimal one-file portable Project. The adapter uses validated slugs, private staging for create, atomic manifest replacement for update, per-slug coordination and sanitized JSON outcomes. Optional documents, installation/local state, bindings, rename, runtime/provider integration, Git and network remain unsupported.

- feature: add explicit local installation for the minimal Lingo POC. `project install` reads a strict portable manifest and writes an ID-addressed `installation.json` outside the portable root without rewriting portable bytes. Credential resolution, bindings and automatic local-state reconciliation remain unavailable.

- docs: record consolidated POC lifecycle Evidence, reproducible checks and explicit filesystem/security limitations for final human review.

## [2026-09-17]

- docs: adopt Apache-2.0 and establish contribution, conduct, and support policies with structured GitHub Issue and Pull Request templates. No implementation or new Task authorization.

- docs: add the approved Axiom logo and centered README header with verifiable Go 1.26+, main last-commit, and repository-stars badges.

- docs: establish documentation governance with canonical sources, classification, lifecycle and anti-drift rules; align the agent documentation policy and README navigation.

- docs: reconcile product and agent context with the implemented Go foundation; separate roadmap/ADR direction from Specification lifecycle, preserve pending T04 acceptance, and make onboarding portable. Keep README and approved contracts unchanged.

- docs: rewrite the README as a project landing page with problem and audience, verified maturity, conceptual workflow, runnable exploration steps, and links to deeper documentation. Preserve detailed implementation history in existing technical documents; record the absence of a project license file.

## [2026-09-16]

- fix: reject invalid UTF-8 document names at the T02 snapshot producer for T04 lossless JSON metadata; preserve valid U+FFFD, # and ?, retain local defense in depth, and add producer/composition regressions. No T05+ work.

- fix: resolve PR #9 ArtifactDigest.Name compatibility finding: T04 reuses the unchanged T02 document-name predicate, preserves valid names including #, ?, controls and literal U+FFFD without normalization, and rejects malformed Unicode without repair. Add real manifest/Project/snapshot/digest/local-record round-trip and negative boundary regressions; preserve portable protections, H12 and all prior Evidence. No T05+ work.

- fix: apply human-approved H12 / Option B within T04: remove persisted localRevision from local format v1, retain unchanged T02 exact-byte LocalRevision and independent portableRevision metadata. Update closed DTO, mapping, fixtures and regressions; reject obsolete field without migration or reuse.
- docs: reconcile Specification/Clarifications/Plan/Tasks and T04 Evidence with explicit human authority; preserve earlier decisions and Evidence. T04 Ready for human re-review, not Accepted; T05–T21 remain unstarted.
- fix: address PR #9 human review within T04: preserve arbitrary local path text without filesystem policy; map domain identity diagnostics to local schema fields. Add public codec regressions; retain invalid-text rejection and shared domain rules.
- docs: investigate ambiguous persisted localRevision versus T02 exact-byte CAS; record both options and recommend single revision pending explicit human decision. T04 blocked on that decision; no revision-model change or T05+ implementation.
- feature: deliver authorized Specification 002 T04 strict local installation JSON codec with exact formatVersion 1, closed metadata DTOs, safe diagnostics, no partial records, explicit missing/corrupt distinction and consumer-owned T02 metadata reuse. Share existing domain identity validation without changing its rules. Add version/structure/security/round-trip tests and static boundary Evidence; no filesystem persistence or T05+ work.
- docs: record T01–T03 Accepted / merged, verified baseline `1de3b02d97818138c32f6b2a07555cfe1ffd4a9b`, T04 Ready for human implementation review and T05–T21 Not started. T04 merge grants no T05 authority; preserve prior lifecycle history and approved contracts.

## [2026-09-15]

- fix: address PR #8 human review within T03: reject relative/local URI paths in logical references and known credential payloads in identifier fields; bound canonical output during serialization. Add encode/decode, escaped-syntax, writer-bound and positive regressions; retain prior implementation Evidence. T01/T02 contracts unchanged; T04–T21 Not started; human re-review required.

- implementation: deliver Specification 002 T03 strict portable manifest codec, closed DTOs, canonical round trips, declaration-state preservation, resource limits, structural security rejection and sanitized diagnostics. Pin experimentally validated YAML parser v3.0.5; add golden, schema, abuse, bounds, pairwise, port integration, fuzz and dependency-boundary tests. T01/T02 Accepted / merged; T03 Ready for human implementation review; T04–T21 Not started. T03 merge does not authorize T04.

## [2026-09-14]

- implementation: deliver authorized Specification 002 T02 consumer-owned application ports, complete snapshots and revisions, exact preview-bound authority, safe ordered issues and truthful portable/local commit outcomes. Add contract/fault/barrier tests and deterministic dependency checks. T01 Accepted / merged (PR #6); T02 Ready for human implementation review; T03–T21 Not started. No concrete codec, persistence, CLI or Git execution.

- implementation: deliver authorized Specification 002 T01 pure Go domain: immutable Project identity, declaration/reference invariants, conservative locators, complete proposed-state materialization and presence-preserving equivalence. Add behavior tests and domain I/O boundary verification; retain reproducible Evidence. Specification/Plan/Tasks Approved; T01 ready for human implementation review; T02–T21 Not started.

Earlier Tasks review on this date (historical):

- planning: record approved/merged PR #4 and explicit Tasks-only authorization; add 21 Specification 002 Tasks with dependency DAG, FR/SEC/AC ownership, H1–H11/ADR/Plan traceability and future platform/security Evidence obligations. Plan: Approved; Tasks: In review; Implementation: Not authorized. Preserve prior decisions and validation history.

- specification: record PR #4 Git Authority approval as H11; preserve H1–H10 and separate Project mutation, optional local Git commit and explicitly authorized remote sync/push, with independent authority/outcomes and no false rollback or local-state export.
- planning: remove resolved Git Authority review gates; defer concrete Git mechanisms and automation design with future Evidence. Reconcile status references and PR description to H1–H11/current scope. Ready for final human Plan review; no Tasks or Implementation.

Earlier H10 reconciliation on this date (historical):

- planning: reconcile PR #4 atomicity decision as H10 across Plan, Specification, Clarifications and ADR-0004. Preserve logical Project atomicity and pre/post-commit outcomes; leave multi-file transaction, staging, lock and syscall choices to implementation with Linux/macOS Evidence. Project model and init/update contract approved; remaining Git Authority review explicit. No Tasks or Implementation.

Earlier reconciliation on this date (historical):

- specification: reconcile PR #4's latest human decision as H9: partial update intent is allowed; domain materializes and validates complete proposed Project state before application-authorized complete persistence. Preserve H1–H8 and original approval history.
- planning: align FR-018, AC-15, use cases and planned verification; forbid direct partial manifest mutation or validation bypass; identify remaining init/update and Git/authority review concerns. Plan ready for new human review; no Tasks or Implementation.
- architecture: refine Accepted ADR-0004 and conceptual model with the same update contract; preserve confirmed identity, portability, minimal init and separate Git authority boundaries. Update H9 index references and correct stale architectural/context references to ADR-0003's existing 2026-09-10 acceptance, without changing that ADR.

## [2026-09-12]

- specification: reopen/reconcile Specification 002 and Clarifications after subsequent human Plan review; preserve original 2026-09-11 approval and record H1–H8 replacing/refining location, minimum and FR-012/update contracts.
- architecture: extend Accepted ADR-0004 with immutable ID versus mutable slug/name, portable working copy versus local state, incremental mutation and optional dedicated Git backing with explicit remote authority; no new ADR or sync engine.
- planning: reconcile Plan for minimal init, explicit update, safe slug move, rollback/concurrency and ID-addressed state continuity; extend future AC-13–AC-18 and security traceability. Ready for human re-review; Tasks and Implementation remain blocked.

Earlier review in this same date (retained historical entries):

- architecture: record Accepted ADR-0004 — Portable Project Manifest from human Plan review; distinguish the durable versioned contract, current axiom.yaml representation and initial schema details.
- planning: reconcile Specification 002 Plan with distinct absent/unconfigured/empty intent and internal installation.json formatVersion; extend future round-trip, no-op and local-version failure coverage.
- docs: reconcile ADR index, conceptual boundary and lifecycle references; preserve Specification/clarification history and ADR-0001–0003. Plan awaits human re-review and final approval; no Tasks or Implementation.

## [2026-09-11]

- planning: add Specification 002 Plan for human review after PR #3 merged, covering slice architecture, strict manifest, local state, safe persistence, security and AC-to-test Evidence; Tasks and Implementation remain gated by explicit Plan approval.

- specification: approve Specification 002 — Lingo Project Initialization after final human review on 2026-09-11; Q1–Q6 resolved and planning authorized after PR #3 merges, in a new change, with implementation still gated by an approved Plan.

- specification: reconcile Specification 002 with human-approved Q1–Q6 decisions; simplify required configuration, specify UUID v4 and strict axiom.yaml, native Linux/macOS local state, presence-only Runtime observations and conservative Repository matching.
- security: distinguish deterministic secret rejection from optional best-effort scanning; express write-target protection as a behavioral invariant covering traversal, symlink redirection and TOCTOU.
- docs: align journeys, FR/SEC/AC coverage, clarifications, index, roadmap and README; record final Approved status and resolved clarifications, without creating Plan, Tasks or implementation.

## [2026-09-10]

- specification: propose Lingo Project Initialization with portable/local boundaries, deterministic creation and installation behavior, security criteria, acceptance evidence, and open clarifications; stop before planning or implementation.
- docs: link Specification 002 from the index, roadmap and README; reconcile stale README references with Accepted ADR-0003.

- architecture: accept ADR-0002 with an independent Axiom SDD harness, domain, and lifecycle informed by Spec-Kit as a strategic upstream reference.
- architecture: accept ADR-0003 with Lingo as Axiom's local executable control plane while preserving Axiom as product, domain, policies, and contracts; implementation remains gated by an approved Specification.
- architecture: refine Project, Execution, Agent, Provider, Integration, Capability, Runtime, Transport, Agent Profile, Model Profile, Agent Planner, Orchestrator, and Business Context boundaries.
- security: separate portable Project configuration from local state and require credential references instead of versioned secrets.
- docs: record no runtime, architectural, behavioral, or file-format compatibility commitment and preserve deliberate divergence.
- docs: add control-plane direction and roadmap for Project configuration, runtime/model portability, capability negotiation, multi-agent orchestration, thin runtime skills, and a future Project Wizard.
- research: preserve Scenario 001 and Scenario 002 as historical evidence while recording the later human decision.
- planning: document an approximately weekly Spec-Kit Upstream Watch as future work without selecting or implementing its mechanism.

## [2026-08-12]

- research: correct Scenario 002 methodology by separating unexpected findings from manually validated false positives and reporting seeded recall.
- test: require exact stable-reference matches, validate unexpected-finding classifications, and preserve original model execution evidence.
- architecture: keep ADR-0002 Proposed with C as the evidence-supported leading hypothesis; no Scenario 003 or implementation authorized.

## [2026-08-11]

- research: run the controlled Axiom and GitHub Spec-Kit `v0.16.2` comparison and preserve temporary reproducibility evidence.
- architecture: propose ADR-0002 recommending conceptual compatibility without a mandatory Spec-Kit dependency.
- docs: publish durable findings, overlap analysis, strategy ranking, measured metrics, and reconsideration conditions.
- research: add Scenario 002 comparing current Axiom, experimental Axiom-native analyze/converge, and a confined Spec-Kit adapter with accuracy, failure, upgrade, and multi-repository evidence.
- architecture: keep ADR-0002 Proposed and retain C as the leading hypothesis after capability-level B vs C evidence.

## [2026-08-08]

- product: add the normative Axiom Constitution and classified product foundation.
- architecture: define the initial conceptual model, provider boundaries, and accept Project as distinct from Repository in ADR-0001.
- specification: propose the Codex agent harness generation vertical slice.
- research: compare four possible relationships with GitHub Spec-Kit without adopting it.
- dogfooding: simulate a Go pull-request review agent and prioritize P0, P1, P2, and Research gaps.

## [2026-08-07]

- feature: bootstrap the public Axiom repository with its Codex agent harness.
- feature: add product, architecture, decision, research, security, and development documentation.
- security: add repository ignore rules, sensitive-file validation, and public-repository policies.
- test: cover local sensitive-file validation, including staged index content.
