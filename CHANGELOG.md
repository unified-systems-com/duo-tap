# Changelog

## [0.3.1](https://github.com/unified-systems-com/duo-tap/compare/v0.3.0...v0.3.1) (2027-01-02)


### Bug Fixes

* require tap 0.10.0 ([4dc8735](https://github.com/unified-systems-com/duo-tap/commit/4dc87359fc70b3fad67c7d6af310769769dc675f))
* require tap 0.10.0 ([e58d1cc](https://github.com/unified-systems-com/duo-tap/commit/e58d1ccb90ef41d1ddc3bd0033097600a6aaaa67))

## [0.3.0](https://github.com/unified-systems-com/duo-tap/compare/v0.2.1...v0.3.0) (2026-12-31)


### ⚠ BREAKING CHANGES

* requires tap 0.10 and identity_core 0.3.0; tap 0.9 and earlier are no longer supported.

### Bug Fixes

* run on tap 0.10 ([3bd05ec](https://github.com/unified-systems-com/duo-tap/commit/3bd05ec3d0b9db3a112dd5230977d210e5078053))

## [0.2.1](https://github.com/unified-systems-com/duo-tap/compare/v0.2.0...v0.2.1) (2026-12-08)


### Bug Fixes

* raise the tap floor to v0.7.1 and identity_core to v0.2.1 (tap[#1760](https://github.com/unified-systems-com/duo-tap/issues/1760)) ([c13562a](https://github.com/unified-systems-com/duo-tap/commit/c13562a3971679ba97f40af06ed7b39d08314708))
* raise the tap floor to v0.7.1 and identity_core to v0.2.1 (tap[#1760](https://github.com/unified-systems-com/duo-tap/issues/1760)) ([18b5af1](https://github.com/unified-systems-com/duo-tap/commit/18b5af119cb0971282eccc521ad40aff453081ed))

## [0.2.0](https://github.com/unified-systems-com/duo-tap/compare/v0.1.3...v0.2.0) (2026-12-02)


### ⚠ BREAKING CHANGES

* requires tap 0.6.4 or later; a database holding duo's pre-reset chain is reloaded, not upgraded.
* requires tap 0.6.4 or later and identity_core 0.2.0 or later; a database built under an earlier duo release is reloaded, not upgraded.

### Features

* one 0001_baseline at the tap 0.6.0 floor, generated against v0.6.4 ([7860dfa](https://github.com/unified-systems-com/duo-tap/commit/7860dfacd465a3caaa356e88fc970208ba9cdeb8))
* require tap 0.6.4; drop the pre-reset migration chain ([1c2f750](https://github.com/unified-systems-com/duo-tap/commit/1c2f7503acffb175df082644c5489bdf15a00a81))

## [0.1.3](https://github.com/unified-systems-com/duo-tap/compare/v0.1.2...v0.1.3) (2026-11-25)


### Bug Fixes

* ship the history event-time migration on the tap v0.5.0 floor ([85e564d](https://github.com/unified-systems-com/duo-tap/commit/85e564d476cf92733410e38b94e13c9d0a8f5c03))
* ship the history event-time migration on the tap v0.5.0 floor ([fc94fb4](https://github.com/unified-systems-com/duo-tap/commit/fc94fb4b796f75ee28d6428724608412676b89c1))

## [0.1.2](https://github.com/unified-systems-com/duo-tap/compare/v0.1.1...v0.1.2) (2026-11-24)


### Features

* declare event time for every model (tap v0.4.7) ([5b27375](https://github.com/unified-systems-com/duo-tap/commit/5b2737534e8cf555c1195063d68e66f9c7ea123d))
* declare event time for every model (tap v0.4.7) ([1bf7301](https://github.com/unified-systems-com/duo-tap/commit/1bf7301895b5fcacfec4c5cd276f4fabc87bdced))
* tap v0.4.9 — spine copies migration, format "1" documents ([8357b12](https://github.com/unified-systems-com/duo-tap/commit/8357b12be78610b1d86aca5c7926327d0eb45bc1))
* tap v0.4.9 — spine copies migration, format "1" documents ([40467d9](https://github.com/unified-systems-com/duo-tap/commit/40467d903c57c738e3bab777d985c225bc0daf77))

## [0.1.1](https://github.com/unified-systems-com/duo-tap/compare/v0.1.0...v0.1.1) (2026-11-17)


### Features

* declare Dimension nodes for this plugin's dimension keys ([#33](https://github.com/unified-systems-com/duo-tap/issues/33)) ([a4cbfee](https://github.com/unified-systems-com/duo-tap/commit/a4cbfee0e378e3b83f0454ef7e86025f53d7a4ba))
