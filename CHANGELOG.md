# Changelog

## [2.0.0](https://github.com/joke/zim-gopass/compare/v1.1.3...v2.0.0) (2026-12-23)


### ⚠ BREAKING CHANGES

* the module now loads only if the tool is on PATH when the shell starts. Setups that rely on asdf with direnv, without asdf shims on PATH, no longer get completions or init scripts.

### Features

* remove the asdf fallback ([1c61264](https://github.com/joke/zim-gopass/commit/1c612642d99485e5106981c959bc1b8b86f7743a))


### Bug Fixes

* regenerate cached files reliably ([85d50cd](https://github.com/joke/zim-gopass/commit/85d50cd4e54aab3a7f87ebc5a344df7c97071a4b))
* skip dotfiles in the zsh hooks ([9feae65](https://github.com/joke/zim-gopass/commit/9feae6511bec56faf301a4e3b8fa73bd8944856f))

## [1.1.3](https://github.com/joke/zim-gopass/compare/v1.1.2...v1.1.3) (2023-03-12)


### Bug Fixes

* new version detection message ([3f2ca5f](https://github.com/joke/zim-gopass/commit/3f2ca5f8b949df904e41a8ecfb678dcd80792a2f))

## [1.1.2](https://github.com/joke/zim-gopass/compare/v1.1.1...v1.1.2) (2023-03-12)


### Bug Fixes

* new version detection message ([d415b5f](https://github.com/joke/zim-gopass/commit/d415b5f7c9171d3383d0af8100189b4d03a71917))

### [1.1.1](https://github.com/joke/zim-gopass/compare/v1.1.0...v1.1.1) (2022-09-18)


### Bug Fixes

* script error ([b356c17](https://github.com/joke/zim-gopass/commit/b356c17542f16e4c2740cdb3288adbb3677f863d))

## [1.1.0](https://github.com/joke/zim-gopass/compare/v1.0.1...v1.1.0) (2022-09-17)


### Features

* check dumpfile after completion update ([89e3de9](https://github.com/joke/zim-gopass/commit/89e3de9b4d4ada13531530fc156226b8a234d43f))

### [1.0.1](https://github.com/joke/zim-gopass/compare/v1.0.0...v1.0.1) (2022-09-16)


### Bug Fixes

* completion generation ([214342e](https://github.com/joke/zim-gopass/commit/214342e86a91d7ae33a318dcd9dfee7156709089))

## 1.0.0 (2022-09-16)


### Features

* gopass completions ([354d499](https://github.com/joke/zim-gopass/commit/354d499fcb857ab60885a265d29ad8452bf927fe))


### Miscellaneous Chores

* release 1.0.0 ([61b7f3d](https://github.com/joke/zim-gopass/commit/61b7f3dbe506e798df1b55ade5ad61c46f76dd61))
