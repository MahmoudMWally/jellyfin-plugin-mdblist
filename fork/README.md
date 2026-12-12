# Fork: exclude from sync

This fork carries one change on top of [MDBList/jellyfin-plugin-mdblist](https://github.com/MDBList/jellyfin-plugin-mdblist):
**Keep out of sync** settings (exclude collections, libraries and picked titles), kept in `fork/exclude.patch`.

## How updates work

`.github/workflows/fork-release.yaml` runs every day:

1. Finds upstream's newest release tag.
2. Applies `fork/exclude.patch` to it, builds and runs the tests.
3. Publishes a release here and adds it to this fork's Jellyfin repository manifest.

Nothing is pushed to the code, so the patch is the only thing to maintain.
If the patch stops applying, the workflow opens an issue and the last good version stays installed.

## Versions

Upstream `A.B.C.D` becomes fork `A.(B+100).C.(D*10 + revision)`, e.g. upstream 1.0.0.21 is fork 1.100.0.210.
The fork is always newer than upstream, so Jellyfin never replaces it with the original.
To release a patch-only change, raise the number in `fork/revision` and run the workflow by hand.

## Jellyfin repository URL

```
https://raw.githubusercontent.com/MahmoudMWally/jellyfin-plugin-mdblist/gh-pages/manifest.json
```

## Updating the patch

```bash
git clone --branch <upstream tag> https://github.com/MDBList/jellyfin-plugin-mdblist.git && cd jellyfin-plugin-mdblist
git apply --3way ../fork/exclude.patch   # fix conflicts, build, test
git add -A && git commit -m "Keep chosen shows and movies out of MDBList sync"
git format-patch -1 --stdout > ../fork/exclude.patch
```
