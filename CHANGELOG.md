# Changelog

All notable changes to this project are documented in this file.

This project follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
From the first release onward, this file is maintained automatically by
[release-please](https://github.com/googleapis/release-please) from
[Conventional Commits](https://www.conventionalcommits.org/) — please do not edit
released sections by hand.

## [0.3.1](https://github.com/zwrose/ha-grilla/compare/v0.3.0...v0.3.1) (2026-12-19)


### Bug Fixes

* ask for a restart when awscrt is stale after an update ([#53](https://github.com/zwrose/ha-grilla/issues/53)) ([d90999f](https://github.com/zwrose/ha-grilla/commit/d90999f5fa6cfe41ea30611c42bba5039f86839d)), closes [#51](https://github.com/zwrose/ha-grilla/issues/51)

## [0.3.0](https://github.com/zwrose/ha-grilla/compare/v0.2.6...v0.3.0) (2026-12-19)


### Features

* add an opt-in client heartbeat option ([#41](https://github.com/zwrose/ha-grilla/issues/41)) ([bed425a](https://github.com/zwrose/ha-grilla/commit/bed425a5c8faf437c181c840bac2268dbc8d5de6))


### Bug Fixes

* always report grill temperatures in Fahrenheit ([#48](https://github.com/zwrose/ha-grilla/issues/48)) ([af57519](https://github.com/zwrose/ha-grilla/commit/af5751926dc4f296dda4f5d7cf6c5a2f798d5e92))
* look up the grill's device by id when syncing firmware ([#38](https://github.com/zwrose/ha-grilla/issues/38)) ([12a421d](https://github.com/zwrose/ha-grilla/commit/12a421df0ac1911a5bf39548232c4f942000dc49))
* reload once after reauth and share HA's HTTP session ([#40](https://github.com/zwrose/ha-grilla/issues/40)) ([59133ad](https://github.com/zwrose/ha-grilla/commit/59133ad2ac644f9c8bee9446a9be26e7a0bd526f))
* skip probe 2 entities on single-probe models ([#39](https://github.com/zwrose/ha-grilla/issues/39)) ([fe0a2f2](https://github.com/zwrose/ha-grilla/commit/fe0a2f254e844723189222b753c9b39f1e3cf647))

## [0.2.6](https://github.com/zwrose/ha-grilla/compare/v0.2.5...v0.2.6) (2026-09-02)


### Bug Fixes

* require aiogrilla 0.2.4 for the vendor's new IoT client-id policy ([#28](https://github.com/zwrose/ha-grilla/issues/28)) ([2207e71](https://github.com/zwrose/ha-grilla/commit/2207e7109b66a271c4476f4895beee84099c5886))


### Dependencies

* Bump actions/checkout from 6.0.3 to 7.0.0 ([#20](https://github.com/zwrose/ha-grilla/issues/20)) ([b631277](https://github.com/zwrose/ha-grilla/commit/b631277500d39ebcadef1ef301ff1cc21336315e))
* Bump actions/setup-python from 6.2.0 to 7.0.0 ([#23](https://github.com/zwrose/ha-grilla/issues/23)) ([7e745f8](https://github.com/zwrose/ha-grilla/commit/7e745f89c649f3582c34592a4b94d51763bb0805))
* Bump home-assistant/actions ([#18](https://github.com/zwrose/ha-grilla/issues/18)) ([4345f91](https://github.com/zwrose/ha-grilla/commit/4345f910f19fc57f71fb2ab4c0a27c65b8c7447f))
* Bump home-assistant/actions/hassfest ([#27](https://github.com/zwrose/ha-grilla/issues/27)) ([393102d](https://github.com/zwrose/ha-grilla/commit/393102de64e2fd7b7c04de70c259300e56723aa7))

## [0.2.5](https://github.com/zwrose/ha-grilla/compare/v0.2.4...v0.2.5) (2026-06-13)


### Bug Fixes

* add 'stable' status state translation ([#16](https://github.com/zwrose/ha-grilla/issues/16)) ([64b1407](https://github.com/zwrose/ha-grilla/commit/64b1407a4c0d50999a4f5c57ec01cc6304e4de34))

## [0.2.4](https://github.com/zwrose/ha-grilla/compare/v0.2.3...v0.2.4) (2026-06-10)


### Dependencies

* Bump home-assistant/actions ([#13](https://github.com/zwrose/ha-grilla/issues/13)) ([fd120fa](https://github.com/zwrose/ha-grilla/commit/fd120fa300c320372cb6d06261af670b3da137a0))

## [0.2.3](https://github.com/zwrose/ha-grilla/compare/v0.2.2...v0.2.3) (2026-06-10)


### Bug Fixes

* clarify the model picker sets the device model, not its name ([#9](https://github.com/zwrose/ha-grilla/issues/9)) ([d766711](https://github.com/zwrose/ha-grilla/commit/d7667113803c52adbcb780ee3c2fd661f4264834))


### Dependencies

* **deps:** Bump actions/checkout from 4.3.1 to 6.0.3 ([#4](https://github.com/zwrose/ha-grilla/issues/4)) ([2e16d4f](https://github.com/zwrose/ha-grilla/commit/2e16d4f6f280e29b76e0615337a63782fe1977ac))
* **deps:** Bump actions/setup-python from 5.6.0 to 6.2.0 ([#3](https://github.com/zwrose/ha-grilla/issues/3)) ([0567cf7](https://github.com/zwrose/ha-grilla/commit/0567cf782f3c4c3fc8da3432be792bf5585a3b70))
* **deps:** Bump gitleaks/gitleaks-action from 2.3.9 to 3.0.0 ([#2](https://github.com/zwrose/ha-grilla/issues/2)) ([db44741](https://github.com/zwrose/ha-grilla/commit/db4474180192771ed27d50b34f10d554d61eb939))
* **deps:** Bump googleapis/release-please-action from 4.4.1 to 5.0.0 ([#5](https://github.com/zwrose/ha-grilla/issues/5)) ([946c99f](https://github.com/zwrose/ha-grilla/commit/946c99fe13ab71d07120ee0ab73f1cb5d8e48c2f))

## [0.2.2](https://github.com/zwrose/ha-grilla/compare/v0.2.1...v0.2.2) (2026-06-08)


### Bug Fixes

* create entities before opening the live stream ([16f81c7](https://github.com/zwrose/ha-grilla/commit/16f81c7f4d69432a62d268e7b48186f19b46f918))

## [0.2.1](https://github.com/zwrose/ha-grilla/compare/v0.2.0...v0.2.1) (2026-06-08)


### Bug Fixes

* label the model picker by grill name with clearer help text ([a836dab](https://github.com/zwrose/ha-grilla/commit/a836dabf57574d65706184e157fd6f1b80c76537))


### Documentation

* replace paraphrased LICENSE with the verbatim Apache-2.0 text ([84f66d3](https://github.com/zwrose/ha-grilla/commit/84f66d3d75892b06216acc4e1a9dd4d1bcf06731))

## [0.2.0](https://github.com/zwrose/ha-grilla/compare/v0.1.0...v0.2.0) (2026-06-08)


### Features

* initial release of ha-grilla ([48f8daf](https://github.com/zwrose/ha-grilla/commit/48f8daf6ff0f77c9fdd4921580aec567dc73eec3))

## [Unreleased]

- Initial public release.
