# Changelog

## [2.2.2](https://github.com/PauloDevelo/opencode-completion-gate/compare/v2.2.1...v2.2.2) (2026-12-05)


### Bug Fixes

* **ado-pr:** fail fast on a finished failing build ([#22](https://github.com/PauloDevelo/opencode-completion-gate/issues/22)) ([d4fdf9f](https://github.com/PauloDevelo/opencode-completion-gate/commit/d4fdf9f06e0be9084be311a719078bd88416a3e7))

## [2.2.1](https://github.com/PauloDevelo/opencode-completion-gate/compare/v2.2.0...v2.2.1) (2026-11-24)


### Bug Fixes

* **ado-pr:** never pass without build evidence or a policy record ([#20](https://github.com/PauloDevelo/opencode-completion-gate/issues/20)) ([53a777a](https://github.com/PauloDevelo/opencode-completion-gate/commit/53a777a83032b0c72fe7ae2e378dc8c221ade8de))

## [2.2.0](https://github.com/PauloDevelo/opencode-completion-gate/compare/v2.1.0...v2.2.0) (2026-11-19)


### Features

* **gate:** write a structured run record for every evaluation ([#18](https://github.com/PauloDevelo/opencode-completion-gate/issues/18)) ([625c650](https://github.com/PauloDevelo/opencode-completion-gate/commit/625c65066df57deda09802860ab3811a3f6a1c15))

## [2.1.0](https://github.com/PauloDevelo/opencode-completion-gate/compare/v2.0.1...v2.1.0) (2026-11-19)


### Features

* **config:** accept one command per platform for run ([#16](https://github.com/PauloDevelo/opencode-completion-gate/issues/16)) ([17299e9](https://github.com/PauloDevelo/opencode-completion-gate/commit/17299e9984b9c75beb387eea182aff05c842e240))

## [2.0.1](https://github.com/PauloDevelo/opencode-completion-gate/compare/v2.0.0...v2.0.1) (2026-11-18)


### Bug Fixes

* keep polling PR policies while CI is still running ([#14](https://github.com/PauloDevelo/opencode-completion-gate/issues/14)) ([40713c4](https://github.com/PauloDevelo/opencode-completion-gate/commit/40713c4be72744ce71df1b3094f68bbb532c4fbe))

## [2.0.0](https://github.com/PauloDevelo/opencode-completion-gate/compare/v1.3.1...v2.0.0) (2026-10-15)


### ⚠ BREAKING CHANGES

* requires OpenCode V2 (@opencode/plugin >= 2.0); the V1 plugin API is no longer supported. The commands/gate.md markdown command is removed because the plugin registers /gate itself.

### Features

* port to the OpenCode V2 plugin API ([#12](https://github.com/PauloDevelo/opencode-completion-gate/issues/12)) ([385a93c](https://github.com/PauloDevelo/opencode-completion-gate/commit/385a93cab5f74e2e75677401e9c5a57fa47c785c))

## [1.3.1](https://github.com/PauloDevelo/opencode-completion-gate/compare/v1.3.0...v1.3.1) (2026-09-09)


### Bug Fixes

* honor bootstrap retry override before session creation ([#10](https://github.com/PauloDevelo/opencode-completion-gate/issues/10)) ([8cccd1e](https://github.com/PauloDevelo/opencode-completion-gate/commit/8cccd1ede29ead0325c18f6923e22d920353615d))

## [1.3.0](https://github.com/PauloDevelo/opencode-completion-gate/compare/v1.2.0...v1.3.0) (2026-09-09)


### Features

* preserve active agent after feedback in completion gate ([#8](https://github.com/PauloDevelo/opencode-completion-gate/issues/8)) ([77814c9](https://github.com/PauloDevelo/opencode-completion-gate/commit/77814c98685e9babc8a30d413b81ebac8781a8a9))

## [1.2.0](https://github.com/PauloDevelo/opencode-completion-gate/compare/v1.1.1...v1.2.0) (2026-09-06)


### Features

* add completion-gate command creator skill ([#6](https://github.com/PauloDevelo/opencode-completion-gate/issues/6)) ([843c9ec](https://github.com/PauloDevelo/opencode-completion-gate/commit/843c9ec80498bb233631ea241bee976e5573d7d9))

## [1.1.1](https://github.com/PauloDevelo/opencode-completion-gate/compare/v1.1.0...v1.1.1) (2026-09-06)


### Bug Fixes

* parse equals-form retry overrides ([7473ee7](https://github.com/PauloDevelo/opencode-completion-gate/commit/7473ee770af1e8cf21a00e54fd3fe7d7251dd66e))

## [1.1.0](https://github.com/PauloDevelo/opencode-completion-gate/compare/v1.0.0...v1.1.0) (2026-09-06)


### Features

* per-command max retries for /gate --only ([addc6ad](https://github.com/PauloDevelo/opencode-completion-gate/commit/addc6ad97f2ed154d448119ff63049683dd89b5c))


### Bug Fixes

* add AGENTS.md + /gate command ([0bfe0b7](https://github.com/PauloDevelo/opencode-completion-gate/commit/0bfe0b7bd1aadcc492524ee82940ff0cb4395e0f))
* normalize repository URL per npm pkg fix ([b3bef58](https://github.com/PauloDevelo/opencode-completion-gate/commit/b3bef58bf69672ff2070d1c07c447b7914a73b48))

## 1.0.0 (2026-09-06)


### Features

* standard npm layout for opencode-completion-gate ([221f69c](https://github.com/PauloDevelo/opencode-completion-gate/commit/221f69c41a680fe6143a383252396e69ba27518e))


### Bug Fixes

* create tmp opencode dir in test helper for fresh CI runners ([36be834](https://github.com/PauloDevelo/opencode-completion-gate/commit/36be834ed69becee4b2fa4690f695d32827ae877))

## 1.0.0

- Initial public release of `opencode-completion-gate`.
- Per-session quality gate (`/gate`) with `command`, `ado-pr`, and `opencode-review` assertions.
