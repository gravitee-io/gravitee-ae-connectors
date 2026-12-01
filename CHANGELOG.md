## [3.0.3](https://github.com/gravitee-io/gravitee-ae-connectors/compare/3.0.2...3.0.3) (2026-12-01)


### Bug Fixes

* **deps:** align jakarta.annotation-api on 3.0.0, as in APIM ([07b5f31](https://github.com/gravitee-io/gravitee-ae-connectors/commit/07b5f31620e5313ccdde932e6ac185a5a4c9662b))

## [3.0.2](https://github.com/gravitee-io/gravitee-ae-connectors/compare/3.0.1...3.0.2) (2026-12-01)


### Bug Fixes

* **connector-ws:** use HttpHeaders.headers() instead of HeadersMultiMap removed in Vert.x 5.2 ([c80cbca](https://github.com/gravitee-io/gravitee-ae-connectors/commit/c80cbcad281bfea2cdfd221535448e949d7c4ba3))
* **connector-ws:** use jakarta.annotation.PostConstruct, ignored as javax by Spring 7 ([ca7651c](https://github.com/gravitee-io/gravitee-ae-connectors/commit/ca7651c9f12788b947b907287e7897219e4aa7b8))

## [3.0.1](https://github.com/gravitee-io/gravitee-ae-connectors/compare/3.0.0...3.0.1) (2026-10-21)


### Bug Fixes

* **connector:** reuse one WebSocketClient per endpoint across reconnections ([de48432](https://github.com/gravitee-io/gravitee-ae-connectors/commit/de4843226a11e116df1133079147cb5ae998f66c))

# [3.0.0](https://github.com/gravitee-io/gravitee-ae-connectors/compare/2.3.1...3.0.0) (2026-06-17)


### Bug Fixes

* **deps:** update gravitee orb ([45df282](https://github.com/gravitee-io/gravitee-ae-connectors/commit/45df282c52b2ae5699bfaa574067225d7cfb30e3))


### Features

* upgrade to Vert.x 5 (and update dependencies) ([6f8926e](https://github.com/gravitee-io/gravitee-ae-connectors/commit/6f8926e637ee37146383a640b880ae420b1fc95c))


### BREAKING CHANGES

* upgrade to Vert.x 5

## [2.3.1](https://github.com/gravitee-io/gravitee-ae-connectors/compare/2.3.0...2.3.1) (2026-06-17)


### Bug Fixes

* bump gravitee-bom to 8.3.62 and gravitee-node to 8.0.7 ([299b537](https://github.com/gravitee-io/gravitee-ae-connectors/commit/299b53734595a42ccd30519019b5537f88e2687f))

# [2.3.0](https://github.com/gravitee-io/gravitee-ae-connectors/compare/2.2.3...2.3.0) (2026-02-17)


### Features

* add default filters flag to enable default filters in WsTriggerProvider ([09b8a64](https://github.com/gravitee-io/gravitee-ae-connectors/commit/09b8a6469529ea6f8c9cb698694c93a2ae66b0ce))

## [2.2.3](https://github.com/gravitee-io/gravitee-ae-connectors/compare/2.2.2...2.2.3) (2025-12-05)


### Bug Fixes

* **deps:** update dependency io.gravitee.node:gravitee-node to v7.18.0 ([2746617](https://github.com/gravitee-io/gravitee-ae-connectors/commit/2746617525ed04db6f482455495ab2e0f645ee0a))

## [2.2.2](https://github.com/gravitee-io/gravitee-ae-connectors/compare/2.2.1...2.2.2) (2025-10-13)


### Bug Fixes

* **deps:** update dependency io.gravitee:gravitee-parent to v22.6.0 ([235b31a](https://github.com/gravitee-io/gravitee-ae-connectors/commit/235b31a2a4e0f5d694998ca6abd01828b6f40093))

## [2.2.1](https://github.com/gravitee-io/gravitee-ae-connectors/compare/2.2.0...2.2.1) (2025-10-08)


### Bug Fixes

* **deps:** update dependency io.gravitee.alert:gravitee-alert-api to v2.1.18 ([07929a7](https://github.com/gravitee-io/gravitee-ae-connectors/commit/07929a7175d4ad0cc8c3c31f66a8f64d5ef96fca))

# [2.2.0](https://github.com/gravitee-io/gravitee-ae-connectors/compare/2.1.0...2.2.0) (2025-03-07)


### Features

* **deps:** upgrade gravitee dependencies ([302ea78](https://github.com/gravitee-io/gravitee-ae-connectors/commit/302ea789e1b7b9b25da8f556ad1ac03ce1e4c5aa))

# [2.1.0](https://github.com/gravitee-io/gravitee-ae-connectors/compare/2.0.0...2.1.0) (2023-03-20)


### Bug Fixes

* **deps:** bump orb to 2.5 ([55c4828](https://github.com/gravitee-io/gravitee-ae-connectors/commit/55c48288553aa6a3b90becaf3659e729059de40a))


### Features

* allow different engines to connect with independant ssl configuration ([48e838b](https://github.com/gravitee-io/gravitee-ae-connectors/commit/48e838bf49865fd410d6b4becc73eca52db5f05a))

# [2.1.0-alpha.1](https://github.com/gravitee-io/gravitee-ae-connectors/compare/2.0.0...2.1.0-alpha.1) (2023-01-18)


### Features

* allow different engines to connect with independant ssl configuration ([4110f6b](https://github.com/gravitee-io/gravitee-ae-connectors/commit/4110f6bc6fcb2c82f6f52d050158f253a70b4d78))

# [2.0.0](https://github.com/gravitee-io/gravitee-ae-connectors/compare/1.0.0...2.0.0) (2022-12-12)


### chore

* use rxjava3 ([671ac02](https://github.com/gravitee-io/gravitee-ae-connectors/commit/671ac020dddb2eceb9e36c047de7351e3786ae5a))


### Features

* send events on http as default behaviour ([c41439c](https://github.com/gravitee-io/gravitee-ae-connectors/commit/c41439c77e30f32161d781cb0a7831bd946c47d9))
* support proxy ([d61b2e3](https://github.com/gravitee-io/gravitee-ae-connectors/commit/d61b2e368cad37c574131ce44d37731c5f43abfb))


### BREAKING CHANGES

* rxjava3 fully replaces rxjava2

# [2.0.0-alpha.2](https://github.com/gravitee-io/gravitee-ae-connectors/compare/2.0.0-alpha.1...2.0.0-alpha.2) (2022-12-06)


### Features

* send events on http as default behaviour ([44c78fc](https://github.com/gravitee-io/gravitee-ae-connectors/commit/44c78fc38a3f1be7db6081e5e779f53e494dfcc1))
* support proxy ([8f53056](https://github.com/gravitee-io/gravitee-ae-connectors/commit/8f53056f6cf1b106b18d616a35f7b7575319ca75))

# [2.0.0-alpha.1](https://github.com/gravitee-io/gravitee-ae-connectors/compare/1.0.0...2.0.0-alpha.1) (2022-10-21)


### chore

* use rxjava3 ([dd9731d](https://github.com/gravitee-io/gravitee-ae-connectors/commit/dd9731d428faef3e7466a8ab76caa6a73c3dad43))


### BREAKING CHANGES

* rxjava3 fully replaces rxjava2

# 1.0.0 (2022-06-03)


### Features

* Extract Alert Engine WS connector from the main repository ([4b40e9a](https://github.com/gravitee-io/gravitee-ae-connectors/commit/4b40e9a02a942fd1bf5ae0f0bed7345a9884bfae)), closes [gravitee-io/issues#7778](https://github.com/gravitee-io/issues/issues/7778)
