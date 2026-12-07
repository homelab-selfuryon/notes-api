# Changelog

## [0.2.4](https://github.com/homelab-selfuryon/notes-api/compare/v0.2.3...v0.2.4) (2026-12-07)


### Bug Fixes

* **deps:** require serde_json 1.0.157 (RUSTSEC-2026-0649, RUSTSEC-2026-0650) ([#59](https://github.com/homelab-selfuryon/notes-api/issues/59)) ([f219f28](https://github.com/homelab-selfuryon/notes-api/commit/f219f280631169947bb804f98c3560d7a82b3728))

## [0.2.3](https://github.com/homelab-selfuryon/notes-api/compare/v0.2.2...v0.2.3) (2026-12-03)


### Bug Fixes

* **ci:** github-workflows v1.2.1 ([#53](https://github.com/homelab-selfuryon/notes-api/issues/53)) ([8741e08](https://github.com/homelab-selfuryon/notes-api/commit/8741e088e84c203c82534bd5a33f4530e9ce9d23))

## [0.2.2](https://github.com/homelab-selfuryon/notes-api/compare/v0.2.1...v0.2.2) (2026-12-03)


### Bug Fixes

* **deps:** build on trixie, run on distroless cc-debian13 ([#51](https://github.com/homelab-selfuryon/notes-api/issues/51)) ([9e0453f](https://github.com/homelab-selfuryon/notes-api/commit/9e0453f4a98ead7b94906d2372255681c87f765d))

## [0.2.1](https://github.com/homelab-selfuryon/notes-api/compare/v0.2.0...v0.2.1) (2026-12-03)


### Bug Fixes

* **ci:** allow re-running a release from its tag ([#47](https://github.com/homelab-selfuryon/notes-api/issues/47)) ([08b46b9](https://github.com/homelab-selfuryon/notes-api/commit/08b46b98dc6596346c2f1511cc64a3379dc3b477))
* **deps:** update dependency homelab-selfuryon/platform-kit to v0.3.0 ([#48](https://github.com/homelab-selfuryon/notes-api/issues/48)) ([b5d8b85](https://github.com/homelab-selfuryon/notes-api/commit/b5d8b85fda77c574610762ac09f009fb9e9fe53f))

## [0.2.0](https://github.com/homelab-selfuryon/notes-api/compare/v0.1.3...v0.2.0) (2026-12-02)


### Features

* enable metrics and add the render-diff job ([#46](https://github.com/homelab-selfuryon/notes-api/issues/46)) ([3a01064](https://github.com/homelab-selfuryon/notes-api/commit/3a01064824956b1518fe397b7033d4ec0ed7831f))
* serve Prometheus metrics on METRICS_PORT ([#43](https://github.com/homelab-selfuryon/notes-api/issues/43)) ([ef1c9ea](https://github.com/homelab-selfuryon/notes-api/commit/ef1c9ea5e85c27d7eaf01104af35f7ad9a364e6e))

## [0.1.3](https://github.com/homelab-selfuryon/notes-api/compare/v0.1.2...v0.1.3) (2026-11-25)


### Bug Fixes

* **db:** run the database on PostgreSQL 19 ([#31](https://github.com/homelab-selfuryon/notes-api/issues/31)) ([b58985c](https://github.com/homelab-selfuryon/notes-api/commit/b58985c5f4b3a30b7d6fdace9266d6af52f4bffb))

## [0.1.2](https://github.com/homelab-selfuryon/notes-api/compare/v0.1.1...v0.1.2) (2026-11-17)


### Bug Fixes

* **deps:** replace chrono with time ([#20](https://github.com/homelab-selfuryon/notes-api/issues/20)) ([1819059](https://github.com/homelab-selfuryon/notes-api/commit/18190599201e618a70e128c5fefd62e79e567511))

## [0.1.1](https://github.com/homelab-selfuryon/notes-api/compare/v0.1.0...v0.1.1) (2026-11-16)


### Bug Fixes

* **deps:** update rust crate jsonwebtoken to v12 ([#18](https://github.com/homelab-selfuryon/notes-api/issues/18)) ([472e72f](https://github.com/homelab-selfuryon/notes-api/commit/472e72f64089a07be80bc7a718cf6f1c4e6b1328))

## 0.1.0 (2026-11-11)


### Features

* initial notes-api ([2fc15b2](https://github.com/homelab-selfuryon/notes-api/commit/2fc15b2c5ff05af1218578ede8c5d446e75380d9))


### Bug Fixes

* **ci:** Register gets packages: read; app jobs skip the template itself ([#2](https://github.com/homelab-selfuryon/notes-api/issues/2)) ([7d1c27a](https://github.com/homelab-selfuryon/notes-api/commit/7d1c27a22f4c99e47c725eaf9a5fe41f1c0e3dbc))
* listen on [::], platform-kit v0.1.3 ([#3](https://github.com/homelab-selfuryon/notes-api/issues/3)) ([a5f8d95](https://github.com/homelab-selfuryon/notes-api/commit/a5f8d9588acb0c6a1174191edabad4c243cb0659))
