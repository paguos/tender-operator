# Changelog

## [0.5.5](https://github.com/paguos/tender-operator/compare/v0.5.4...v0.5.5) (2026-12-28)


### Bug Fixes

* **deps:** bump google.golang.org/api ([#25](https://github.com/paguos/tender-operator/issues/25)) ([54ef4b7](https://github.com/paguos/tender-operator/commit/54ef4b7221ca60af4013038c4f8ca8b8ef64bf58))

## [0.5.4](https://github.com/paguos/tender-operator/compare/v0.5.3...v0.5.4) (2026-12-14)


### Bug Fixes

* **deps:** bump the go group across 1 directory with 4 updates ([#20](https://github.com/paguos/tender-operator/issues/20)) ([4396226](https://github.com/paguos/tender-operator/commit/4396226dc176bd3ab32c48ea9b574cdad06e7eaa))

## [0.5.3](https://github.com/paguos/tender-operator/compare/v0.5.2...v0.5.3) (2026-12-14)


### Bug Fixes

* **deps:** bump golang ([#19](https://github.com/paguos/tender-operator/issues/19)) ([1abfb61](https://github.com/paguos/tender-operator/commit/1abfb617f61ddf1b47139e4ca1a0a386538230f3))

## [0.5.2](https://github.com/paguos/tender-operator/compare/v0.5.1...v0.5.2) (2026-12-09)


### Bug Fixes

* **deps:** bump the go group across 1 directory with 5 updates ([#15](https://github.com/paguos/tender-operator/issues/15)) ([b93c645](https://github.com/paguos/tender-operator/commit/b93c6453188caa0a6d8aafd679e0dd2266917641))

## [0.5.1](https://github.com/paguos/tender-operator/compare/v0.5.0...v0.5.1) (2026-12-09)


### Bug Fixes

* **deps:** bump golang ([#14](https://github.com/paguos/tender-operator/issues/14)) ([3529d80](https://github.com/paguos/tender-operator/commit/3529d80533819ac954d1ee341591c3afede4a0a3))

## [0.5.0](https://github.com/paguos/tender-operator/compare/v0.4.0...v0.5.0) (2026-11-30)


### Features

* let a Bucket grant read access to its metadata (readBucket) ([#11](https://github.com/paguos/tender-operator/issues/11)) ([216480d](https://github.com/paguos/tender-operator/commit/216480db90aa0b6b626887174ba4d63cc1be48b7))

## [0.4.0](https://github.com/paguos/tender-operator/compare/v0.3.0...v0.4.0) (2026-11-28)


### Features

* grant project roles to Identities from an allow list ([#9](https://github.com/paguos/tender-operator/issues/9)) ([1a3ac69](https://github.com/paguos/tender-operator/commit/1a3ac697401d74ea541f957f19c6cb33d7a8d243))

## [0.3.0](https://github.com/paguos/tender-operator/compare/v0.2.1...v0.3.0) (2026-11-22)


### Features

* expose Prometheus metrics for resources and cloud calls ([#7](https://github.com/paguos/tender-operator/issues/7)) ([1113ef1](https://github.com/paguos/tender-operator/commit/1113ef1a46ce8e07cf18dfdd9814c5ce081b5eba))

## [0.2.1](https://github.com/paguos/tender-operator/compare/v0.2.0...v0.2.1) (2026-11-22)


### Bug Fixes

* write status with merge patches to avoid conflicts ([#5](https://github.com/paguos/tender-operator/issues/5)) ([e4fe4bd](https://github.com/paguos/tender-operator/commit/e4fe4bda0f3abaf94500d4ee5937d635ea01cde5))

## [0.2.0](https://github.com/paguos/tender-operator/compare/v0.1.0...v0.2.0) (2026-11-22)


### ⚠ BREAKING CHANGES

* Bucket.spec.credentialsSecret and the <name>-gcs Secret are gone. Create an Identity and list it under spec.access instead.

### Features

* split service accounts into an Identity kind ([#3](https://github.com/paguos/tender-operator/issues/3)) ([a863fd0](https://github.com/paguos/tender-operator/commit/a863fd08a84fad07297ee1a24df89752f37d7e2d))

## 0.1.0 (2026-11-22)


### Features

* Bucket operator for Google Cloud Storage ([9b44d8c](https://github.com/paguos/tender-operator/commit/9b44d8c19bf7b55598e279bd07997bfe236efe32))


### Miscellaneous Chores

* restart versioning at 0.1.0 ([7c3356a](https://github.com/paguos/tender-operator/commit/7c3356a33f4d650178e47d6e4149ae400bc8b6fc))
