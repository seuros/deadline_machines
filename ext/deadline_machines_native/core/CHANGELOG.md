# Changelog

## [0.6.1](https://github.com/seuros/deadline_machines/compare/deadline-machines-v0.6.0...deadline-machines-v0.6.1) (2026-12-31)


### Bug Fixes

* **deps:** require magnus 0.10 and matryona-machines 0.8 ([71d0ea3](https://github.com/seuros/deadline_machines/commit/71d0ea33039ddcc4013945b34f943f6d3f85031c))

## [0.6.0](https://github.com/seuros/deadline_machines/compare/deadline-machines-v0.5.0...deadline-machines-v0.6.0) (2026-11-17)


### Features

* add a ContinuousClock that keeps counting through suspend ([97d7c6c](https://github.com/seuros/deadline_machines/commit/97d7c6ce0fcdec72e9ed9fd6bc1b60ab19016ae0))

## [0.5.0](https://github.com/seuros/deadline_machines/compare/deadline-machines-v0.4.0...deadline-machines-v0.5.0) (2026-11-16)


### ⚠ BREAKING CHANGES

* split Deadline into a native Data value, Scope and CancelToken

### Features

* split Deadline into a native Data value, Scope and CancelToken ([9a4a4ad](https://github.com/seuros/deadline_machines/commit/9a4a4ad1f51feef7fd88d55b1419eee5e93cf5ff))

## [0.4.0](https://github.com/seuros/deadline_machines/compare/deadline-machines-v0.3.0...deadline-machines-v0.4.0) (2026-11-06)


### Features

* await cancellation and bridge to tokio-util tokens ([72118dc](https://github.com/seuros/deadline_machines/commit/72118dc316a4281f9fbcbb82c536e72b35cac0c2))


### Bug Fixes

* keep test modules out of the packaged crate ([2719800](https://github.com/seuros/deadline_machines/commit/27198003e6883be4eab975c15cd0a3e14614d808))

## [0.3.0](https://github.com/seuros/deadline_machines/compare/deadline-machines-v0.2.0...deadline-machines-v0.3.0) (2026-11-03)


### Features

* add optional Tokio deadline adapter ([6a36628](https://github.com/seuros/deadline_machines/commit/6a366288d4738f99affc172c62e6c49ca5caae37))

## [0.2.0](https://github.com/seuros/deadline_machines/compare/deadline-machines-v0.1.0...deadline-machines-v0.2.0) (2026-11-01)


### Features

* **core:** add Scope, RBS signatures, release config and CI ([24018c3](https://github.com/seuros/deadline_machines/commit/24018c39edcb12634f92057d699e1f2ad936ad4a))
* deadline propagation and cooperative cancellation ([9858496](https://github.com/seuros/deadline_machines/commit/9858496f48cc0eca1edf8df613f9974fa15abba2))


### Bug Fixes

* ship the core's test files so the packaged crate builds ([0340bc6](https://github.com/seuros/deadline_machines/commit/0340bc6ec958cb1983212f4cd0b9943cc36aef5c))
