# AGENTS.md

Guidance for AI coding agents (Claude Code, Codex, Cursor, GitHub Copilot and others) working in this repository.

This is the public Swift Package Manager–only mirror of the Tenjin iOS SDK. It is a binary distribution with no SDK source: `Package.swift` exposes the committed `TenjinSDK.xcframework`, which is built elsewhere by Tenjin's release process. The full distribution (CocoaPods podspec, release notes, root header, integration docs) lives in `tenjin/tenjin-ios-sdk`, which ships the same xcframework. Customers add this repo in Xcode as a package dependency and resolve it by git tag.

## Commands

- `swift package dump-package`: validates `Package.swift`. It creates an untracked `.build/` (there is no `.gitignore`), so delete it afterwards.
- `swift build` and `xcodebuild` on this package are not meaningful. The package is binary-only, iOS-only and declares no `platforms:`, and `xcodebuild -scheme TenjinSDK` reports "Supported platforms ... is empty". To verify it, add the package to an iOS app in Xcode and build and run on a simulator or device.
- Check that the xcframework matches `tenjin/tenjin-ios-sdk` for the same release by running this in both checkouts and comparing: `find TenjinSDK.xcframework -type f -print0 | sort -z | xargs -0 shasum | shasum`. Also `diff` the two `Package.swift` files; they are identical today.
- To list the public API: Objective-C selectors are in `TenjinSDK.xcframework/ios-arm64/TenjinSDK.framework/Headers/*.h`; Swift-visible API is the `public` declarations in `.../Modules/TenjinSDK.swiftmodule/*.swiftinterface` (includes internal classes; document only what the README already presents).

## Where things live

- `TenjinSDK.xcframework/`: release artifact with `ios-arm64` and `ios-arm64_x86_64-simulator` slices, dSYMs, and the shipped privacy manifest `PrivacyInfo.xcprivacy`. Never hand-edit it. `Headers/` is public API. `PrivateHeaders/` and the `TenjinSDK.Private` module are internal; never document them.
- `.swiftpm/xcode/`: committed Xcode workspace and per-user state. It is not part of the package. Don't add to it or edit it.
- `README.md`: an older copy of the `tenjin/tenjin-ios-sdk` README. It lacks newer sections (e.g. App-Open Deeplink, User Profile). Its only SPM-specific content is the "Swift Package Manager" step pointing at this repo. The canonical integration guide is the `tenjin/tenjin-ios-sdk` README.

## Architecture

- `Package.swift`: one library product `TenjinSDK` backed by `.binaryTarget(name: "TenjinSDK", path: "./TenjinSDK.xcframework")`. Because the path is local, there is no `url` or `checksum` to maintain. SPM checks out the tag and uses the committed framework.
- `swift-tools-version:5.3` is the minimum that supports `binaryTarget`. Raising it raises the minimum Xcode for every SPM customer.
- There is no version field anywhere in the package. The version is the git tag (`X.Y.Z`, no `v` prefix). Customers pin it with Xcode's version rules.
- `.github/workflows/release.yml` runs when a PR into `master` is merged and its head branch starts with `release-`:
  1. Parses `X.Y.Z` from the branch name `release-X.Y.Z` and fails if it isn't semver.
  2. Fails if a release with that version already exists.
  3. Copies the release notes from the matching `tenjin/tenjin-ios-sdk` GitHub Release, falling back to the PR body.
  4. Creates the tag and GitHub Release at the merge commit.
- There is no CocoaPods publish here.

## Adding or changing a public API method

API changes are not made here: the SDK is built elsewhere and arrives as a new xcframework in a release PR. What is legitimately edited here: `README.md`, `.github/`, and `Package.swift` only when the matching change is made in `tenjin/tenjin-ios-sdk`, so the two stay identical. For documentation:

1. Make API documentation changes in the `tenjin/tenjin-ios-sdk` README first. It is the maintained guide.
2. Edit this README only for SPM-specific install steps, or to resync it wholesale from `tenjin/tenjin-ios-sdk` (then restore the SPM step's link to this repo). Don't hand-port single sections, which makes the drift worse.
3. Every selector in a sample must exist in the shipped `Headers/` or `.swiftinterface`. Use `<SDK_KEY>` placeholders, never real keys.

## Conventions

- Don't add `platforms:`, dependencies or extra targets. They change resolution for every customer and would diverge from the sibling repo.

## Gotchas

- **The branch name drives the release.** A merged PR from `release-<anything>` runs the release job. If `<anything>` isn't `X.Y.Z` the job fails; any other branch name skips it. Don't name non-release branches `release-*`.
- **Release notes are copied from `tenjin/tenjin-ios-sdk`.** They come from `tenjin/tenjin-ios-sdk`'s GitHub Release, which is empty today (its notes extraction only matches the legacy format), so SPM releases get an empty body. Fix that upstream in `tenjin/tenjin-ios-sdk`'s `release.yml`.
- **An empty sibling release body is copied as-is.** The `[ ! -s notes.md ]` fallback only catches a missing release: `gh ... -q .body` still writes a newline for an empty body.
- **SPM caches by tag.** Re-pointing or deleting a published tag breaks customers' `Package.resolved`. Never move tags.
- **`.build/` is not ignored.** It appears after any local `swift package` command. Don't commit it.

## Testing and verification

- There is no PR CI. The only workflow is `release.yml`, which runs on merged `release-*` PRs.
- Before a PR:
  - `Package.swift` edits: run `swift package dump-package` and `diff` against the sibling repo.
  - Workflow edits: check that the branch-name parsing and the `gh release` calls still match the steps above.
  - README edits: check samples against the headers.
- Real SDK behaviour can only be verified in an iOS app on a simulator or device.

## Releases and versioning

- Tenjin's release process opens a `chore(release): Release X.Y.Z` PR from branch `release-X.Y.Z`. It replaces `TenjinSDK.xcframework/` with the same build that goes to `tenjin/tenjin-ios-sdk`.
- Merging that PR tags `X.Y.Z` and creates the GitHub Release.
- The xcframework must be byte-identical to the one in `tenjin/tenjin-ios-sdk` at the same tag (see Commands).
- Never hand-edit the binary or create, move or delete tags by hand.

## Commits and pull requests

- Use Conventional Commits with an imperative, lower-case summary (e.g. `chore: add the MIT licence`, `docs: ...`, `ci: ...`). Squash merges append `(#N)`. `chore(release):` is reserved for release PRs.
- No commitlint or git hooks are configured.
- Fill in `.github/pull_request_template.md`, at minimum "Proposed Changes".
