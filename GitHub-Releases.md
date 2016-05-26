## GitHub RC Release w/ Phing

From the dev branch, type:

```bash
$ phing full-build-all
$ git add --all && git commit -m 'Updating build.'
$ phing rc-release
```

## Formal GitHub Release w/ Phing

From the dev branch, type:

```bash
$ phing full-build-all
$ git add --all && git commit -m 'Updating build.'
$ phing release
```

Or, from a previous `release/` branch, you can do a new release that is based on that previous release branch; e.g., a formal release that is based on a previous RC release.

```bash
$ git checkout release/16xxxx-RC
$ phing full-build-all
$ git add --all && git commit -m 'Updating build.'
$ phing release
```

---

## Requirements

- You need to have Git and you need to have the [Hub](https://github.com/github/hub) tool installed already.

---

## What does Phing save me from doing manually?

- It knows how to create `release/` branches.
- It knows how to create annotated git release tags for you.
- It knows how to upload the `.zip`, `.tar.gz`, and a possible `.phar` file to GitHub for you.
- It knows how to collect the changelog entries and attach those to your GitHub release.
- It knows how to do an RC release; e.g., `release/16xxxx-RC` and without merging into master.
- It knows how to do a formal release where `release/16xxxx` is created automatically, then merged into master.
- It knows how to flag an RC release on GitHub as a pre-release automatically.
- It knows that a Pro release should always be posted as a Draft only and not made public.
- It knows how to present you with URLs (when it's done) that lead to the GitHub release pages.
- It knows how to automatically do the lite variation release also. In the case of an RC release, only the dev branch is updated on the remote. In the case of a formal release, both the dev and master branches are updated; i.e., the dev branch is merged into master before the annotated release tag is created.
- It's smart enough to stop when any of the following are not as expected:
  - You must run `$ phing release` from either the dev branch, or from an existing release branch that you want to base the new release on. It's also able to detect if you're doing a release from an existing release that is an exact match to the release you're asking it to perform.
  - If you have a dirty repo it stops.
  - If the remote has commits that you do not, it stops.
  - If the remote already has an identical release tag, it stops.
  - If the remote already has an identical release/ branch, it stops.
  - If your repo is missing a dev or master branch, or if either of them are not already associated with a remote tracking branch as would be expected, it stops.
