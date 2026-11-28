# Fork notes (hanamizuki/flutter_client)

This fork builds the Fluxer mobile app for our own iPhone, signed by our own
Apple team and installed over the air from our self-hosted server. Upstream is
[fluxerapp/flutter_client](https://github.com/fluxerapp/flutter_client). The
server fork is [hanamizuki/fluxer](https://github.com/hanamizuki/fluxer).

## Branches

| Branch | What it is |
|---|---|
| `canary`, `beta`, `stable` | Upstream's branches as they were when we forked. We don't commit to them or keep them current; upstream changes are merged straight into `hana`. |
| `hana` | Upstream `canary` plus our changes. The app is built from here. |
| feature branches | One per change, opened as a pull request into `hana`. |

We follow upstream **`canary`**. To see all of our changes:
`git diff upstream/canary...hana --stat`.

GitHub keeps the workflows that came with the fork disabled, so upstream's CI
doesn't run here.

Host names, addresses and paths of our machines never go into this public
repository. The scripts read them from a private env file (`FLUXER_FORK_ENV`,
default `~/Agents/references/fluxer-fork.env`).

## Our changes

1. **iOS identity** (`ios/`): one commit, `fork: sign the iOS app with our own
   Apple team`. Bundle IDs `com.fluxer…` become `tw.hanamizuki.fluxer…`, the
   team `3G5837T29K` becomes `Q9DF4CGJX3`, the app group `group.com.fluxer`
   becomes `group.tw.hanamizuki.fluxer`, and the entitlements our team can't
   use are gone: push (`aps-environment`), associated domains, declared age
   range, App Attest and communication notifications. These are committed
   settings, so building or opening the project in Xcode needs no extra step.
2. **`fork/`**: these notes and `ios-ota.sh`.

When an upstream merge conflicts in one of the `ios/` files above, take
upstream's side of the file and make the same edits again (`git show` on the
identity commit shows them all). Upstream changes `project.pbxproj` often, so
expect this now and then.

## Take upstream changes

```sh
git fetch upstream
git switch -c sync/$(date +%Y%m%d) origin/hana
git merge upstream/canary               # resolve conflicts, if any
git push -u origin HEAD                 # then open a PR into hana
```

Build and try the result (below) before merging the pull request.

## Build and publish

A fresh clone or worktree first needs the submodules (`dart_sdk`, `fluxer`),
the module switch files from `dart tool/configure_build.dart --profile=ios-store`
and the generated Riverpod files from `dart run build_runner build` (see
CONTRIBUTING.md). The script does all three itself.

```sh
fork/ios-ota.sh                 # build, package and publish to the install page
fork/ios-ota.sh --no-publish    # build and package only: build/ota/Fluxer.ipa
```

It builds the `stable` flavor (`tool/dart_defines/stable.json`) with a
timestamp build number, so iOS treats every build as an update, checks the
signature, zips `Runner.app` into `Fluxer.ipa`, writes `manifest.plist`, and
swaps both into the install page's folder. The previous IPA stays there as
`Fluxer.prev.ipa`; to roll back, move it back to `Fluxer.ipa` and install again.

It needs a Mac with Xcode signed in to team `Q9DF4CGJX3` (the development
profile must list the phone), flutter, cocoapods, rustup and cmake (the
webcrypto native build needs cmake). Run it in a desktop session, or a tmux
whose login keychain is unlocked: over a plain SSH session codesign fails with
`errSecInternalComponent`. In that case write the command into a `.command`
file and start it with `open`, which runs it in the desktop session.

This build can't receive push notifications: upstream's push relay sends with
the Fluxer team's APNs key, which can't reach an app signed by another team.
