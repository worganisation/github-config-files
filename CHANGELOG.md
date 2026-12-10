# CHANGELOG

<!-- version list -->

## v0.14.7 (2026-12-10)

### Chores

- Add a seven-day Renovate cooldown
  ([#415](https://github.com/worganisation/github-config-files/pull/415),
  [`1a489c8`](https://github.com/worganisation/github-config-files/commit/1a489c83125ad7a5bfcf4b24b88769f5ac1f2503))

- **renovate**: Shorten the patch release cooldown
  ([#416](https://github.com/worganisation/github-config-files/pull/416),
  [`849771d`](https://github.com/worganisation/github-config-files/commit/849771d20ad23b5ce89a124769379ef461c26a87))


## v0.14.6 (2026-12-01)

### Bug Fixes

- Create repository sync PRs with chore titles
  ([#414](https://github.com/worganisation/github-config-files/pull/414),
  [`7471ff4`](https://github.com/worganisation/github-config-files/commit/7471ff44f1d8909477225455562e244bc4530fe7))


## v0.14.5 (2026-11-30)

### Bug Fixes

- **slack**: Report per-Pi deployment outcomes
  ([#413](https://github.com/worganisation/github-config-files/pull/413),
  [`7aa5e27`](https://github.com/worganisation/github-config-files/commit/7aa5e271078aa599a6589ff673a4cc1bae37cc18))


## v0.14.4 (2026-11-29)

### Bug Fixes

- **notifications**: Identify releases in mobile previews
  ([#412](https://github.com/worganisation/github-config-files/pull/412),
  [`eb779cc`](https://github.com/worganisation/github-config-files/commit/eb779cc9df1dc0d2a81902e05719d04729e45dab))


## v0.14.3 (2026-11-29)

### Bug Fixes

- **notifications**: Keep release highlights factual and proportionate
  ([#411](https://github.com/worganisation/github-config-files/pull/411),
  [`920f3de`](https://github.com/worganisation/github-config-files/commit/920f3de4c6b98a8f4afa86076fe9b4b6b6a6f84e))


## v0.14.2 (2026-11-27)

### Bug Fixes

- **notifications**: Restore emoji to release category headings
  ([#410](https://github.com/worganisation/github-config-files/pull/410),
  [`6808a12`](https://github.com/worganisation/github-config-files/commit/6808a12bfccd5794a6af29e3a3127ebc9b341c65))


## v0.14.1 (2026-11-27)

### Bug Fixes

- **notifications**: Format release details for Slack
  ([#409](https://github.com/worganisation/github-config-files/pull/409),
  [`a430643`](https://github.com/worganisation/github-config-files/commit/a430643e536bdd81205291e04661bf3062bfc4a3))


## v0.14.0 (2026-11-27)

### Bug Fixes

- Reduce semantic release log verbosity
  ([#393](https://github.com/worganisation/github-config-files/pull/393),
  [`c8b1a93`](https://github.com/worganisation/github-config-files/commit/c8b1a93eb7e98594693f7aab710342a8fa8744d6))

- Select nearest open ancestor for auto-created PRs
  ([#382](https://github.com/worganisation/github-config-files/pull/382),
  [`09785da`](https://github.com/worganisation/github-config-files/commit/09785daa16227d404b41362794e955416ebb7b2b))

### Chores

- **deps**: Update actions/github-script action to v9
  ([#407](https://github.com/worganisation/github-config-files/pull/407),
  [`5ef3166`](https://github.com/worganisation/github-config-files/commit/5ef316688409cdc7a1d4a46d5e34c3bb3add146e))

- **deps**: Update dependency node to v26
  ([#398](https://github.com/worganisation/github-config-files/pull/398),
  [`04e5550`](https://github.com/worganisation/github-config-files/commit/04e55503a663d6c8e2b0439e2186f7a0c50dc0d0))

- **deps**: Update github actions
  ([#391](https://github.com/worganisation/github-config-files/pull/391),
  [`4c1beff`](https://github.com/worganisation/github-config-files/commit/4c1beff19fbb5bb044547f94e13ba38a07f74151))

- **renovate**: Remove update schedule and raise PR limit
  ([#383](https://github.com/worganisation/github-config-files/pull/383),
  [`4b2f4b9`](https://github.com/worganisation/github-config-files/commit/4b2f4b9874916880a96764ea34b12ffd5c96fe16))

### Features

- **notifications**: Summarize release notes with Ollama
  ([#406](https://github.com/worganisation/github-config-files/pull/406),
  [`4cee8ad`](https://github.com/worganisation/github-config-files/commit/4cee8ad2304df75f8fdb0cdb9006fcabd41fbdbe))


## v0.13.2 (2026-11-26)

### Bug Fixes

- Simplify Slack sync reply formatting
  ([`9b1b80e`](https://github.com/worganisation/github-config-files/commit/9b1b80ec49a035aa47b88eb5694866d5e02ee7e7))


## v0.13.1 (2026-11-26)

### Bug Fixes

- Include downstream PR links in Slack release threads
  ([`a7c497f`](https://github.com/worganisation/github-config-files/commit/a7c497f9ec2a3c6fc2e0ed08ecef4ecff971f648))


## v0.13.0 (2026-11-26)

### Features

- Improve personal Slack release announcements
  ([`484dacf`](https://github.com/worganisation/github-config-files/commit/484dacf030d4c09260351e38599c149f73b40888))


## v0.12.2 (2026-11-25)

### Bug Fixes

- Simplify parsing generated release headings
  ([#402](https://github.com/worganisation/github-config-files/pull/402),
  [`46d6217`](https://github.com/worganisation/github-config-files/commit/46d6217910c0ea7e42e5e48228cabcef617f00ae))


## v0.12.1 (2026-11-25)

### Bug Fixes

- Make Slack release notes and deployment replies easier to read
  ([#401](https://github.com/worganisation/github-config-files/pull/401),
  [`bf70600`](https://github.com/worganisation/github-config-files/commit/bf706006691df1a8a68f90a2ffcc569e6ac1e5c6))


## v0.12.0 (2026-11-25)

### Features

- Report organization releases and material outcomes in Slack threads
  ([#400](https://github.com/worganisation/github-config-files/pull/400),
  [`141c8d7`](https://github.com/worganisation/github-config-files/commit/141c8d73c56bac360daa1775f8e2c55ae9d7a2f2))


## v0.11.1 (2026-11-22)

### Bug Fixes

- Preserve consumer behavior in workflow sync
  ([#397](https://github.com/worganisation/github-config-files/pull/397),
  [`5a95887`](https://github.com/worganisation/github-config-files/commit/5a95887909fedcc64d2d5d5d234ed8568869ed4f))


## v0.11.0 (2026-11-22)

### Bug Fixes

- **ci**: Align HACV integration and benchmarks with uv
  ([#385](https://github.com/worganisation/github-config-files/pull/385),
  [`8b4763a`](https://github.com/worganisation/github-config-files/commit/8b4763a65ece2cb255c770bbd60ad39332dbacbe))

- **ci**: Authenticate CodSpeed uploads with job-scoped OIDC
  ([#386](https://github.com/worganisation/github-config-files/pull/386),
  [`1cd3710`](https://github.com/worganisation/github-config-files/commit/1cd371065baef15c567be0bacb38074a56290201))

### Chores

- Keep matrix native test workflows repository-owned
  ([#392](https://github.com/worganisation/github-config-files/pull/392),
  [`0a5b115`](https://github.com/worganisation/github-config-files/commit/0a5b1152f8fc714fd1754999b255c8a533386f9e))

- Open Renovate major upgrade PRs without approval
  ([#396](https://github.com/worganisation/github-config-files/pull/396),
  [`e578726`](https://github.com/worganisation/github-config-files/commit/e578726db167f3b8bbb4cec6e55a477a6a16e1a4))

- Standardise semantic-release defaults
  ([#390](https://github.com/worganisation/github-config-files/pull/390),
  [`891e4f3`](https://github.com/worganisation/github-config-files/commit/891e4f345950c9096a8d00b71bd2ff681c686a8c))

- **ci**: Disable synced HACV CodSpeed benchmarks
  ([#387](https://github.com/worganisation/github-config-files/pull/387),
  [`5938095`](https://github.com/worganisation/github-config-files/commit/5938095335db383c8f29b827c69fdcf1ebf76520))

- **deps**: Update dependency certifi to v2026.10.18 [security]
  ([#394](https://github.com/worganisation/github-config-files/pull/394),
  [`4516316`](https://github.com/worganisation/github-config-files/commit/451631662726a43ffd1cf9cd9e0a420b472ce8d0))

- **deps**: Update dependency urllib3 to v2.8.0 [security]
  ([#395](https://github.com/worganisation/github-config-files/pull/395),
  [`0de7fb9`](https://github.com/worganisation/github-config-files/commit/0de7fb980c9fd1236fe41d446cb539d5f05dff3d))

- **sync**: Enroll Authentik repository tooling
  ([#389](https://github.com/worganisation/github-config-files/pull/389),
  [`e37c8b6`](https://github.com/worganisation/github-config-files/commit/e37c8b6db81050e856c38a8313cc69893ee91df7))

### Continuous Integration

- Skip expensive validation on draft PRs
  ([#381](https://github.com/worganisation/github-config-files/pull/381),
  [`30e3fcf`](https://github.com/worganisation/github-config-files/commit/30e3fcfd9ef6f4873eb1be5637028f1a7ee213a9))

### Features

- **ci**: Share isolated LAN deployment SSH setup
  ([#388](https://github.com/worganisation/github-config-files/pull/388),
  [`0b7ce95`](https://github.com/worganisation/github-config-files/commit/0b7ce9549e48edc9a4057ef9bd46acea5d2a6850))


## v0.10.0 (2026-09-26)

### Features

- Add shared Renovate preset ([#370](https://github.com/worganisation/github-config-files/pull/370),
  [`8a87138`](https://github.com/worganisation/github-config-files/commit/8a871384882ea48b3d8fa8817787c78284876650))

### Performance Improvements

- **ci**: Limit repository label sync to label changes
  ([#380](https://github.com/worganisation/github-config-files/pull/380),
  [`b563e50`](https://github.com/worganisation/github-config-files/commit/b563e500b9f7b46a84364a285796a92b2d4f9b70))


## v0.9.0 (2026-09-24)

### Bug Fixes

- **ci**: Require deliberate merges across worganisation
  ([#372](https://github.com/worganisation/github-config-files/pull/372),
  [`f504e21`](https://github.com/worganisation/github-config-files/commit/f504e21cbc12a94e9aa3f75e42612a1e3cb4c85f))

- **ci**: Share the self-hosted release runtime through the generic template
  ([#379](https://github.com/worganisation/github-config-files/pull/379),
  [`c62c31e`](https://github.com/worganisation/github-config-files/commit/c62c31e5edb6275361804e953686e6c2d0f9fcb5))

- **renovate**: Track workflow templates at their sync source
  ([#378](https://github.com/worganisation/github-config-files/pull/378),
  [`e717895`](https://github.com/worganisation/github-config-files/commit/e7178957d77c09655135c793ffb222d26c32e2aa))

### Chores

- **deps**: Bump pydantic in the uv-dependencies group
  ([#369](https://github.com/worganisation/github-config-files/pull/369),
  [`b2b06cf`](https://github.com/worganisation/github-config-files/commit/b2b06cffc3d495834536c0b4ede950d896de071f))

- **deps**: Centralize Renovate policy
  ([#374](https://github.com/worganisation/github-config-files/pull/374),
  [`62b85b8`](https://github.com/worganisation/github-config-files/commit/62b85b899ed9962eeff5c0568b921f09f49a3af4))

### Features

- **ci**: Enroll Dockarr in shared workflows
  ([#376](https://github.com/worganisation/github-config-files/pull/376),
  [`6176051`](https://github.com/worganisation/github-config-files/commit/617605108c0749c923bee216a38b5919eb5d032b))

- **ci**: Require manually invoked semantic releases
  ([#375](https://github.com/worganisation/github-config-files/pull/375),
  [`a1eb032`](https://github.com/worganisation/github-config-files/commit/a1eb032c8511337836af2645fc4773f7036c69ca))

### Performance Improvements

- **ci**: Consolidate standard PR housekeeping
  ([#373](https://github.com/worganisation/github-config-files/pull/373),
  [`539b889`](https://github.com/worganisation/github-config-files/commit/539b889c12470285760b747e8bb4a4c221213b59))

- **ci**: Retain local uv caches and skip self-hosted uploads
  ([#371](https://github.com/worganisation/github-config-files/pull/371),
  [`6f09061`](https://github.com/worganisation/github-config-files/commit/6f09061b803260231d87c08a30d98f0f4c39b1a2))


## v0.8.7 (2026-09-02)

### Bug Fixes

- **dependabot**: Standardize managed repos on grouped uv updates
  ([#368](https://github.com/worganisation/github-config-files/pull/368),
  [`bc0d48b`](https://github.com/worganisation/github-config-files/commit/bc0d48beb31fc70622667461e1c15e493f874832))


## v0.8.6 (2026-09-02)

### Bug Fixes

- **sync**: Manage Backplane CI with GCF
  ([#367](https://github.com/worganisation/github-config-files/pull/367),
  [`2e0e371`](https://github.com/worganisation/github-config-files/commit/2e0e371b466b03f1aa1d7e179ce26f9072941b92))


## v0.8.5 (2026-09-02)

### Bug Fixes

- **ci**: Accept explicit PR automation token
  ([#366](https://github.com/worganisation/github-config-files/pull/366),
  [`6469002`](https://github.com/worganisation/github-config-files/commit/6469002882e2a328d484b007ed852c851a64756f))


## v0.8.4 (2026-09-01)

### Bug Fixes

- **prek**: Disable empty dependency cache
  ([#365](https://github.com/worganisation/github-config-files/pull/365),
  [`72ea42f`](https://github.com/worganisation/github-config-files/commit/72ea42fa418630871a3e0be762b47077b04df7ff))


## v0.8.3 (2026-09-01)

### Bug Fixes

- **sync**: Clean up retired and migrated targets
  ([#363](https://github.com/worganisation/github-config-files/pull/363),
  [`055b4dd`](https://github.com/worganisation/github-config-files/commit/055b4dd0089bad33e1d5eeb302cea28cbb341f28))

- **sync**: Manage HA release and HACV Python setup
  ([#364](https://github.com/worganisation/github-config-files/pull/364),
  [`d253b54`](https://github.com/worganisation/github-config-files/commit/d253b540cbeac32b4d10cf78833b39f12f4b201f))


## v0.8.2 (2026-09-01)

### Continuous Integration

- Reduce self-hosted runner contention
  ([#362](https://github.com/worganisation/github-config-files/pull/362),
  [`02bf951`](https://github.com/worganisation/github-config-files/commit/02bf951d45c3fb567c0b7208ff2b99053171faec))


## v0.8.1 (2026-09-01)

### Bug Fixes

- **sync**: Manage Frigate Prek workflows
  ([#361](https://github.com/worganisation/github-config-files/pull/361),
  [`4a12920`](https://github.com/worganisation/github-config-files/commit/4a1292057fa29095ea6cb4c59b4878b0c89ae788))


## v0.8.0 (2026-09-01)

### Features

- **sync**: Manage gpu-worker CI baseline
  ([#360](https://github.com/worganisation/github-config-files/pull/360),
  [`fd5efe0`](https://github.com/worganisation/github-config-files/commit/fd5efe0a8f538762eb4d58576ec3309d416df9bb))


## v0.7.4 (2026-08-30)

### Bug Fixes

- **actions**: Configure HA error log checking
  ([#359](https://github.com/worganisation/github-config-files/pull/359),
  [`bd0ff5b`](https://github.com/worganisation/github-config-files/commit/bd0ff5bdfeeb4cdc7afbab56190ecf217f6a55fa))


## v0.7.3 (2026-08-30)

### Bug Fixes

- **sync**: Distribute actionlint runner labels
  ([#358](https://github.com/worganisation/github-config-files/pull/358),
  [`4b6d644`](https://github.com/worganisation/github-config-files/commit/4b6d6440f6b3aa6bd2071ade4c486c791f225fdb))


## v0.7.2 (2026-08-30)

### Bug Fixes

- **actions**: Prevent root-owned HA bytecode caches
  ([#357](https://github.com/worganisation/github-config-files/pull/357),
  [`564b484`](https://github.com/worganisation/github-config-files/commit/564b484091b14b81bced29a8e2f43a2ca3bff327))


## v0.7.1 (2026-08-28)

### Bug Fixes

- **release**: Update pins after organisation move
  ([#356](https://github.com/worganisation/github-config-files/pull/356),
  [`9f3e3be`](https://github.com/worganisation/github-config-files/commit/9f3e3be89dca0a4c26afe167e66d0f1b09523994))


## v0.7.0 (2026-08-28)

### Bug Fixes

- **actions**: Pin GitPython for semantic release
  ([#351](https://github.com/worganisation/github-config-files/pull/351),
  [`4fcbd8e`](https://github.com/worganisation/github-config-files/commit/4fcbd8e3969497bbea4f8ca60e1ef6989807224a))

- **actions**: Preserve trusted PR workflow access
  ([#350](https://github.com/worganisation/github-config-files/pull/350),
  [`fc62958`](https://github.com/worganisation/github-config-files/commit/fc62958e67f312a1627d4a33373ba7bc33a17afe))

- **actions**: Provision release Python with uv
  ([#353](https://github.com/worganisation/github-config-files/pull/353),
  [`bf695f4`](https://github.com/worganisation/github-config-files/commit/bf695f4084707515cefd317acfa3d3305b4e61e1))

- **actions**: Route release SSH over port 443
  ([#352](https://github.com/worganisation/github-config-files/pull/352),
  [`687a218`](https://github.com/worganisation/github-config-files/commit/687a218cdb71a762b4bc39f5af02f3a437c5a651))

- **actions**: Run semantic release without sudo
  ([#354](https://github.com/worganisation/github-config-files/pull/354),
  [`634cba0`](https://github.com/worganisation/github-config-files/commit/634cba03c2cf0348fd8d4dd7fc21e409eed16437))

### Features

- Update workflows to use self-hosted runners
  ([`13b2d9d`](https://github.com/worganisation/github-config-files/commit/13b2d9dab95761af6b02b07ddb33ad71d35e5e2a))


## v0.6.2 (2026-08-24)

### Bug Fixes

- **sync**: Keep LED Matrix workflows bespoke
  ([#348](https://github.com/worganisation/github-config-files/pull/348),
  [`294005a`](https://github.com/worganisation/github-config-files/commit/294005a35099363f15df1c86155f98b1d486a8c9))


## v0.6.1 (2026-08-23)

### Bug Fixes

- **actions**: Audit workflow references and pins
  ([#346](https://github.com/worganisation/github-config-files/pull/346),
  [`dc4c608`](https://github.com/worganisation/github-config-files/commit/dc4c608566d1b3fba433196ee13a6eacd5da608d))

- **ci**: Prevent duplicate PRs per branch
  ([#347](https://github.com/worganisation/github-config-files/pull/347),
  [`8e9ef01`](https://github.com/worganisation/github-config-files/commit/8e9ef0169cdc52df77f3078330f3c9b4c90b5e95))

### Chores

- **deps**: Bump astral-sh/setup-uv from 9.0.0 to 10.0.1
  ([#345](https://github.com/worganisation/github-config-files/pull/345),
  [`3c63789`](https://github.com/worganisation/github-config-files/commit/3c6378928506d18ba76bdcef745a33b271ac98dc))


## v0.6.0 (2026-08-22)

### Continuous Integration

- Move PR Creator to self-hosted runners
  ([`674a1b7`](https://github.com/worgarside/github-config-files/commit/674a1b73bdfb10217c688fc40e4a1199115e2d85))


## v0.5.4 (2026-08-19)

### Continuous Integration

- Grant write permissions for semantic release
  ([`610b3c5`](https://github.com/worgarside/github-config-files/commit/610b3c5b627858ac5aa2f60254060182d4fa1c71))

- Prek autoupdate ([#341](https://github.com/worgarside/github-config-files/pull/341),
  [`869e9d8`](https://github.com/worgarside/github-config-files/commit/869e9d8e3127694e81a07a910a3eca70bafb1aba))

- 🤖 `prek autoupdate` ([#342](https://github.com/worgarside/github-config-files/pull/342),
  [`f150eb1`](https://github.com/worgarside/github-config-files/commit/f150eb19b6484bc9e816f03332bce99d9943a377))


## v0.5.3 (2026-08-10)

### Code Style

- Unify quote usage in templates
  ([`0a8bd64`](https://github.com/worgarside/github-config-files/commit/0a8bd640266c92da2719d59e7405ff13a09df032))


## v0.5.2 (2026-08-10)

### Bug Fixes

- Remove --no-build in uv sync command
  ([`3684e66`](https://github.com/worgarside/github-config-files/commit/3684e661c2a7b3d1a484c5e8a9bed5a3fbe61e68))


## v0.5.1 (2026-08-10)

### Bug Fixes

- Adjust template rendering
  ([`8728132`](https://github.com/worgarside/github-config-files/commit/87281323b55fd46a018352fd554152ef19d435c5))


## v0.5.0 (2026-08-10)

### Continuous Integration

- 🤖 `prek autoupdate` ([#336](https://github.com/worgarside/github-config-files/pull/336),
  [`b7eaa46`](https://github.com/worgarside/github-config-files/commit/b7eaa46e63edcf71e51d0720e2d79b968ad43022))

### Features

- Improve release workflow with deploy keys
  ([`2ea5ecd`](https://github.com/worgarside/github-config-files/commit/2ea5ecd4dcf5c79d6adada44c9ffc632041bca5d))


## v0.4.0 (2026-08-09)

### Features

- Add frigate-config to workflow sync
  ([`8dcb88f`](https://github.com/worgarside/github-config-files/commit/8dcb88fb75d263073d3a3a996ba8d5fda4b11d4a))


## v0.3.3 (2026-08-08)

### Bug Fixes

- Sync workflows with deleteOrphaned option
  ([`fda6e2f`](https://github.com/worgarside/github-config-files/commit/fda6e2f15fb1258facae25a4bdc6acd38eb4f70a))


## v0.3.2 (2026-08-08)

### Continuous Integration

- Improve error handling in sync workflow
  ([`b8560c6`](https://github.com/worgarside/github-config-files/commit/b8560c63010cc973bc2220cbb1f0929b7e834bac))


## v0.3.1 (2026-08-08)

### Continuous Integration

- Update sync action to new version
  ([`dbc808b`](https://github.com/worgarside/github-config-files/commit/dbc808bb16dac98dd2086628c524a7874b6cb240))


## v0.3.0 (2026-08-08)

### Chores

- Remove PR cleanup workflow
  ([`0681f35`](https://github.com/worgarside/github-config-files/commit/0681f3512b28eef7ddcd565736fef67cbdf1f9af))


## v0.2.1 (2026-08-08)

### Bug Fixes

- Enhance package lock process
  ([`5d2f36c`](https://github.com/worgarside/github-config-files/commit/5d2f36cdf82326f73152a8673882555abfefd5ec))


## v0.2.0 (2026-08-08)

### Features

- Automate updating action pins
  ([`dfc05ef`](https://github.com/worgarside/github-config-files/commit/dfc05efd7df2fbc20b3128ab6454fe43a7ff3d7a))


## v0.1.0 (2026-08-08)

- Initial Release
