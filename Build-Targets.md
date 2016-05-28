### For All Project Contributors

#### Build-Related Targets

- `$ phing` or `$ phing build` (default). This runs all build-related routines, except for `i18n-pots.xml` and `version-tokens.xml` that would normally run in the base directory when doing a full build. _**Note:** A change occurred with this build target. It no longer builds the lite variation automatically._

- `$ phing build-lite` This runs all build-related routines (for the lite variation), except for `i18n-pots.xml` and `version-tokens.xml` that would normally run in the base directory when doing a full build.

- `$ phing build-all` This is a shortcut for `$ phing build` and `$ phing build-lite` (i.e., it runs all build variations).

#### Feature-Related Targets

- `$ phing feature-start` (alias: `$ phing feature`) For all project contributors. This can be used to start a new feature branch following the WebSharks Hubflow model. See: https://github.com/websharks/phings/wiki/GitHub-Features

- `$ phing feature-finish` For all project contributors. This can be used to finish a feature branch following the WebSharks Hubflow model. See: https://github.com/websharks/phings/wiki/GitHub-Features

---

### For a Project's Lead Developer

#### Build-Related Targets

- `$ phing full-build` This runs all build-related routines (including `i18n-pots.xml` and `version-tokens.xml` in the base directory).

- `$ phing full-build-lite` This runs all build-related routines (including `i18n-pots.xml` and `version-tokens.xml` in the base directory) for the lite variation.

- `$ phing full-build-all` This is a shortcut for `$ phing full-build` and `$ phing full-build-lite` (i.e., it runs all full build variations).

#### Release-Related Targets

- `$ phing release` (should only be used by the project lead). This performs a release of the software. See: https://github.com/websharks/phings/wiki/GitHub-Releases

- `$ phing release-rc` (should only be used by the project lead). This performs a release of the software. See: https://github.com/websharks/phings/wiki/GitHub-Releases

#### Codex-Related Targets

- `$ phing codex` (should only be used by the project lead or Codex maintainer). This builds a Codex for the project; based on docBlocks.

---

### For a Git `post-receive` Handler

- `$ phing post-receive-build` This runs only the Composer target at this time.

---

### For a CI Server

- `$ phing test` This runs all configured tests for a project, which are intended for CI use only.

---

**See also:** [`src/psr4/targets.xml`](https://github.com/websharks/phings/blob/master/src/psr4/targets.xml) where additional details can be reviewed if you like.