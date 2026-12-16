# Changelog

## [0.9.0](https://github.com/tanchu/swc-plugin-react-source/compare/swc-plugin-react-source-string-v0.8.1...swc-plugin-react-source-string-v0.9.0) (2026-12-16)


### Features

* **overlay:** overlayDisableKey option to turn Alt + click off at runtime ([2452a85](https://github.com/tanchu/swc-plugin-react-source/commit/2452a85fd4f058fdd1c196743db5bfa73f0d347a))
* **overlay:** overlayDisableKey option, fix root matching ([e560d35](https://github.com/tanchu/swc-plugin-react-source/commit/e560d354a8a500b18114a4b4ec6ef8568b5b7fb1))


### Bug Fixes

* respect folder boundaries and Windows separators in root ([b8972fc](https://github.com/tanchu/swc-plugin-react-source/commit/b8972fc611d572521a9c6ee4ff544c6e287574ff))

## [0.8.1](https://github.com/tanchu/swc-plugin-react-source/compare/swc-plugin-react-source-string-v0.8.0...swc-plugin-react-source-string-v0.8.1) (2026-11-24)


### Bug Fixes

* **overlay:** name images and icon buttons by alt and aria-label ([#21](https://github.com/tanchu/swc-plugin-react-source/issues/21)) ([d22559e](https://github.com/tanchu/swc-plugin-react-source/commit/d22559eb7dde6a340f1a54d8603dc84581a781aa))

## [0.8.0](https://github.com/tanchu/swc-plugin-react-source/compare/swc-plugin-react-source-string-v0.7.1...swc-plugin-react-source-string-v0.8.0) (2026-11-23)


### Features

* overlay option for AI agents — Alt+click copies path:line, window.__REACT_SOURCE__ ([#19](https://github.com/tanchu/swc-plugin-react-source/issues/19)) ([6b43deb](https://github.com/tanchu/swc-plugin-react-source/commit/6b43debdd62ebad43f3c6068a4e4b6e7bb8455d1))

## [0.7.1](https://github.com/tanchu/swc-plugin-react-source/compare/swc-plugin-react-source-string-v0.7.0...swc-plugin-react-source-string-v0.7.1) (2026-11-20)


### Bug Fixes

* never tag Fragment and React.Fragment ([#17](https://github.com/tanchu/swc-plugin-react-source/issues/17)) ([c641c03](https://github.com/tanchu/swc-plugin-react-source/commit/c641c03d1c66b5356f6bf7a733dfb7191b0229a1))

## [0.7.0](https://github.com/tanchu/swc-plugin-react-source/compare/swc-plugin-react-source-string-v0.6.0...swc-plugin-react-source-string-v0.7.0) (2026-11-20)


### Features

* preferCallSite option, same as in the Babel and Vite plugins ([#15](https://github.com/tanchu/swc-plugin-react-source/issues/15)) ([57d297a](https://github.com/tanchu/swc-plugin-react-source/commit/57d297acb738a667b26f2333bfa179ecfe935365))

## [0.6.0](https://github.com/tanchu/swc-plugin-react-source/compare/swc-plugin-react-source-string-v0.5.2...swc-plugin-react-source-string-v0.6.0) (2026-11-20)


### Features

* optional libraries option, same as in the Babel and Vite plugins ([0cece49](https://github.com/tanchu/swc-plugin-react-source/commit/0cece49df2ca120270ab9dfe0012d9606dd36aa9))
* optional libraries option, same as in the Babel and Vite plugins ([a8f66c6](https://github.com/tanchu/swc-plugin-react-source/commit/a8f66c6878247981308714ca0b90efd1d4c81a97))

## [0.5.2](https://github.com/tanchu/swc-plugin-react-source/compare/swc-plugin-react-source-string-v0.5.1...swc-plugin-react-source-string-v0.5.2) (2026-11-03)


### Bug Fixes

* publish to npm via trusted publishing ([08eb862](https://github.com/tanchu/swc-plugin-react-source/commit/08eb862a9155f1052ecaa39e48df40a6fcbf5629))

## [0.5.1](https://github.com/tanchu/swc-plugin-react-source/compare/swc-plugin-react-source-string-v0.5.0...swc-plugin-react-source-string-v0.5.1) (2026-11-03)


### Bug Fixes

* declare supported Next.js range in peerDependencies ([96cc17b](https://github.com/tanchu/swc-plugin-react-source/commit/96cc17b2e9c34a607fb721dbbe354327ae5268ff))

## [0.5.0](https://github.com/tanchu/swc-plugin-react-source/compare/swc-plugin-react-source-string-v0.4.0...swc-plugin-react-source-string-v0.5.0) (2026-11-03)


### Features

* support Next.js 16.4.5 (swc_core 79) ([f13a86f](https://github.com/tanchu/swc-plugin-react-source/commit/f13a86f1508429dce1c180f64b4696509935d858))

## [0.4.0](https://github.com/tanchu/swc-plugin-react-source/compare/swc-plugin-react-source-string-v0.3.0...swc-plugin-react-source-string-v0.4.0) (2026-05-04)


### Features

* tag all JSX elements, remove library-based import tracking ([599b5f5](https://github.com/tanchu/swc-plugin-react-source/commit/599b5f5b108f7b03c76d197cff3a1d4f003b7fb8))
* tag all JSX elements, remove library-based import tracking ([57d3f5a](https://github.com/tanchu/swc-plugin-react-source/commit/57d3f5af9dd0e68ec457ab01721c26b1191edd43))
* tag all JSX elements, remove library-based import tracking ([642254e](https://github.com/tanchu/swc-plugin-react-source/commit/642254ee2fac97b9a6ccc5c84cd5c12ab54c3c05))
* tag all JSX elements, remove library-based import tracking ([0273e6d](https://github.com/tanchu/swc-plugin-react-source/commit/0273e6d154625b4887c5af50f655e60d971094cc))


### Bug Fixes

* fix up realese CI ([71864dd](https://github.com/tanchu/swc-plugin-react-source/commit/71864dd00d691f108f38019e7d70c0a80101faeb))
* strip Turbopack virtual path prefix from source locations ([0ac0738](https://github.com/tanchu/swc-plugin-react-source/commit/0ac073862ff655e19d9b6db8913d385d37cdc9ba))
* update README.md ([5374841](https://github.com/tanchu/swc-plugin-react-source/commit/53748414be0135c8bb73b82686d8cd408649eeab))
* update README.md ([907356d](https://github.com/tanchu/swc-plugin-react-source/commit/907356df3329a9d8089b20cd17d730fba8faa187))

## [0.2.4](https://github.com/tanchu/swc-plugin-react-source/compare/swc-plugin-react-source-string-v0.2.3...swc-plugin-react-source-string-v0.2.4) (2026-04-24)


### Bug Fixes

* strip Turbopack virtual path prefix from source locations ([0ac0738](https://github.com/tanchu/swc-plugin-react-source/commit/0ac073862ff655e19d9b6db8913d385d37cdc9ba))

## [0.2.3](https://github.com/tanchu/swc-plugin-react-source/compare/swc-plugin-react-source-string-v0.2.2...swc-plugin-react-source-string-v0.2.3) (2026-02-26)


### Bug Fixes

* update README.md ([5374841](https://github.com/tanchu/swc-plugin-react-source/commit/53748414be0135c8bb73b82686d8cd408649eeab))

## [0.2.2](https://github.com/tanchu/swc-plugin-react-source/compare/swc-plugin-react-source-string-v0.2.1...swc-plugin-react-source-string-v0.2.2) (2026-02-25)


### Bug Fixes

* update README.md ([907356d](https://github.com/tanchu/swc-plugin-react-source/commit/907356df3329a9d8089b20cd17d730fba8faa187))

## [0.2.1](https://github.com/tanchu/swc-plugin-react-source/compare/swc-plugin-react-source-string-v0.2.0...swc-plugin-react-source-string-v0.2.1) (2026-02-25)


### Bug Fixes

* fix up realese CI ([71864dd](https://github.com/tanchu/swc-plugin-react-source/commit/71864dd00d691f108f38019e7d70c0a80101faeb))

## [0.2.0](https://github.com/tanchu/swc-plugin-react-source/compare/swc-plugin-react-source-string-v0.1.0...swc-plugin-react-source-string-v0.2.0) (2026-02-25)


### Features

* tag all JSX elements, remove library-based import tracking ([599b5f5](https://github.com/tanchu/swc-plugin-react-source/commit/599b5f5b108f7b03c76d197cff3a1d4f003b7fb8))
* tag all JSX elements, remove library-based import tracking ([57d3f5a](https://github.com/tanchu/swc-plugin-react-source/commit/57d3f5af9dd0e68ec457ab01721c26b1191edd43))
* tag all JSX elements, remove library-based import tracking ([642254e](https://github.com/tanchu/swc-plugin-react-source/commit/642254ee2fac97b9a6ccc5c84cd5c12ab54c3c05))
* tag all JSX elements, remove library-based import tracking ([0273e6d](https://github.com/tanchu/swc-plugin-react-source/commit/0273e6d154625b4887c5af50f655e60d971094cc))

## 0.1.0 (2026-02-25)


### Features

* tag all JSX elements, remove library-based import tracking ([642254e](https://github.com/tanchu/swc-plugin-react-source/commit/642254ee2fac97b9a6ccc5c84cd5c12ab54c3c05))
* tag all JSX elements, remove library-based import tracking ([0273e6d](https://github.com/tanchu/swc-plugin-react-source/commit/0273e6d154625b4887c5af50f655e60d971094cc))
