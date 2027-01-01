# Changelog

## 1.0.0 (2027-01-01)


### ⚠ BREAKING CHANGES

* TaskGroup.Run now cancels the context of the remaining tasks on the first error.
* the module path changed from github.com/go-foundry/async to github.com/async-contrib/async. Update imports and go.mod accordingly.

### Features

* add ErrorFilter to TaskRunner for filtering expected errors ([9a6c4ea](https://github.com/async-contrib/async/commit/9a6c4ea7ab0fd4c2d8fd9fe1998fca6d577814f4))
* **async:** add task management framework ([2c7f11f](https://github.com/async-contrib/async/commit/2c7f11fac5234a3fe9d168b4ca42be1a367101ab))
* cancel the other group tasks when one fails ([46cdc15](https://github.com/async-contrib/async/commit/46cdc15f856ec0f367e26ff33ce2a4942100c705))
* **runner:** add a configurable shutdown delay after SIGTERM ([#39](https://github.com/async-contrib/async/issues/39)) ([763ffc2](https://github.com/async-contrib/async/commit/763ffc2faff3c234e640c2f7f2a8153203d467d3)), refs [#38](https://github.com/async-contrib/async/issues/38)


### Bug Fixes

* **ci:** merge with the App token so main gets its CI run ([#44](https://github.com/async-contrib/async/issues/44)) ([164ae45](https://github.com/async-contrib/async/commit/164ae454db01232e3ced17f8eff6f7d3ddcbfe8b))
* **github:** correct action versions in update.yml ([f577410](https://github.com/async-contrib/async/commit/f5774100071afd2c090ef303cd5a807957ab59b0))
* stop all scheduler workers when one fails ([e0199e0](https://github.com/async-contrib/async/commit/e0199e06c0fc4cf2328aec75c53d3c0acf7c83bf))


### Code Refactoring

* rename module to github.com/async-contrib/async ([ef4dccf](https://github.com/async-contrib/async/commit/ef4dccf65cc5acd9655b4531e86002e725f85624))
