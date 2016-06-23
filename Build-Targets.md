### For All Project Contributors

#### Build-Related Targets

- `$ phing` or `$ phing build` (default). This runs all build-related routines, except for `i18n-pots.xml`. Another difference is that `version-tokens.xml` that would normally run in the base directory when doing a full build, is excluded, and instead `version-tokens.xml` runs in the `~.build` directory only, which means that it only impacts the final zip distro for testing purposes. Note also that `version-tokens.xml` will force a version bump using `%y%m%m.%now` notation. This is helpful when testing the zip file, as it always forces a version change from one build to the next.

- `$ phing build-lite` The same as `$ phing` (aka: `$ phing build`), but this covers the lite variation.

- `$ phing build-all` This is a shortcut for `$ phing build` and `$ phing build-lite` together.

#### Feature-Related Targets

- `$ phing feature` (alias for: `$ phing feature-start`)
- `$ phing feature-start` See: https://github.com/websharks/phings/wiki/GitHub-Features
- `$ phing feature-finish` See: https://github.com/websharks/phings/wiki/GitHub-Features

---

### For a Project's Lead Developer

#### Build-Related Targets

- `$ phing full-build` This runs all build-related routines.
- `$ phing full-build-lite` This runs all build-related routines for the lite variation.
- `$ phing full-build-all` This is a shortcut for `$ phing full-build` and `$ phing full-build-lite`.

#### Release-Related Targets

- `$ phing release` See: https://github.com/websharks/phings/wiki/GitHub-Releases
- `$ phing release-rc` See: https://github.com/websharks/phings/wiki/GitHub-Releases

_See also: <https://github.com/websharks/phings/wiki/AWS-Uploads>_

#### Bleeding Edge Targets

- `$ phing update-bleeding-edge` See: [comments here](https://github.com/websharks/phings/wiki/AWS-Uploads#using--phing-update-bleeding-edge).

#### Codex-Related Targets

- `$ phing codex` Builds a Codex for the project; based on docBlocks.

---

### For a Git `post-receive` Handler

- `$ phing post-receive-build` Runs only the Composer target at this time.

---

### For a CI Server

- `$ phing test` Runs all configured tests for a project.

---

**See also:** [`src/psr4/targets.xml`](https://github.com/websharks/phings/blob/master/src/psr4/targets.xml) where additional details can be reviewed if you like.