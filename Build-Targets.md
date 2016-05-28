#### All possible build targets:

- `$ phing` or `$ phing build` (default, can be used by all project contributors). This runs all build-related routines, except for `i18n-pots.xml` and `version-tokens.xml` that would normally run in the base directory when doing a full build. _**Note:** A change occurred with this build target. It no longer builds the lite variation automatically._

- `$ phing build-lite` (can be used by all project contributors). This runs all build-related routines (for the lite variation), except for `i18n-pots.xml` and `version-tokens.xml` that would normally run in the base directory when doing a full build. _**Note:** This builds only the lite variation._

- `$ phing full-build` (should only be used by the project lead). This runs all build-related routines (including `i18n-pots.xml` and `version-tokens.xml` in the base directory). _**Note:** This does not build the lite variation._

- `$ phing full-build-lite` (should only be used by the project lead). This runs all build-related routines (including `i18n-pots.xml` and `version-tokens.xml` in the base directory) for the lite variation. _**Note:** This builds only the lite variation._

- `$ phing build-all` (can be used by all project contributors). This is a shortcut for `$ phing build` and `$ phing build-lite` (i.e., it runs all build variations).

- `$ phing full-build-all` (should only be used by the project lead). This is a shortcut for `$ phing full-build` and `$ phing full-build-lite` (i.e., it runs all full build variations).

- `$ phing test` (should only be used by a CI server). This runs all configured tests for a project, which are intended for CI use only.

- `$ phing post-receive-build` (should only be used by a Git post-receive handler). This runs only the Composer target at this time.

- `$ phing codex` (should only be used by the project lead or Codex maintainer). This builds a Codex for the project; based on docBlocks.

- `$ phing feature-start` (alias: `$ phing feature`) For all project contributors. This can be used to start a new feature branch following the WebSharks Hubflow model. See: https://github.com/websharks/phings/wiki/GitHub-Features

- `$ phing feature-finish` For all project contributors. This can be used to finish a feature branch following the WebSharks Hubflow model. See: https://github.com/websharks/phings/wiki/GitHub-Features

- `$ phing release` (should only be used by the project lead). This performs a release of the software. See: https://github.com/websharks/phings/wiki/GitHub-Releases

- `$ phing release-rc` (should only be used by the project lead). This performs a release of the software. See: https://github.com/websharks/phings/wiki/GitHub-Releases

---

**See also:** [`src/psr4/targets.xml`](https://github.com/websharks/phings/blob/master/src/psr4/targets.xml) where additional details can be reviewed if you like.