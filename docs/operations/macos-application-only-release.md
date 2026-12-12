# Publish the macOS application-only discovery correction

Status on 11 December 2026: `PARTIAL`. JavaScript 0.1.9 source preparation
targets Core 1.1.18. No 0.1.9 native archive or publication is qualified yet.

On macOS, `discoverSources(SourceQuery.kind(SourceKind.APPLICATION))` delegates
to Core's application-only inventory. Exact process observations and process-set
revalidation also avoid enumerating microphones. Unfiltered discovery retains
input devices. Public signatures, Relay connector 0.1.6 and ordinary addons
without AEC are preserved.

## Continue on the authorized publishing machine

Use the existing public `pocketstation-io/sdk-js` repository and
[npm publishing procedure](npm-publishing.md). The prepared source and this guide
use `handoff/macos-application-only-0.1.9-publish`. Its initial source-only push
does not dispatch CI or establish locked native build readiness. Publication runs through the existing
GitHub-hosted `publish.yml`; this guide does not select an SSH host, provision
credentials, or establish that another operator has started work.

After the branch is visible, the receiving operator can obtain the actual
handoff commit without changing a release tag:

```sh
git fetch origin refs/heads/handoff/macos-application-only-0.1.9-publish
handoff_commit=$(git rev-parse FETCH_HEAD)
git show --stat "$handoff_commit"
git ls-remote origin refs/heads/handoff/macos-application-only-0.1.9-publish
```

Read the guide at that fetched commit and continue from its latest successor.
The current source requires Core `=1.1.18`, while its Core lock entry still
identifies official 1.1.17 bytes. Resolve and verify the official 1.1.18 checksum
before compiling or opening a PR that starts native CI. Commit that lock update
as a successor and deliver it through the same branch. Keep source preparation,
successful native execution and final release qualification distinct.

The previous [0.1.8 handoff](https://github.com/pocketstation-io/sdk-js/blob/handoff/windows-discovery-0.1.8-publish/docs/operations/windows-discovery-publication-checkpoint.md)
remains immutable. Its qualified archives embed Core 1.1.17 and do not contain
this macOS correction. Preserve its tag, qualification and failed publisher.
Do not rerun its publisher as delivery of 0.1.9 or reuse its manifest.

Before accepting the new handoff, record these observed values:

| Input | Required value |
| --- | --- |
| SDK and all six native package versions | `0.1.9` |
| Core dependency | Exact registry `=1.1.18`, with verified official archive checksum |
| Relay connector | `0.1.6` |
| Handoff source | Actual pushed branch and commit, independently read back |
| Final release source | Actual reviewed clean main commit after normal PR integration |
| Qualification | One successful `qualify-distribution.yml` run for that release commit |
| Archives | Root and six native tarballs from that run, with seven SHA-256 values |
| Manifest | SHA-256 of that run's `release-manifest.json` |
| Publisher | Verify-only and actual publication run URLs using those same inputs |

Core dependency resolution is currently pending. Do not fabricate a Cargo.lock
checksum, substitute a local checkout, or publish compatibility values without
the matching native addon. Run the local gates in the publishing procedure
before source delivery. Normal PR/main checks must pass before qualification.

The receiving npm owner confirms publication access on the authorized machine
and owns the actual publisher execution; this Mac's npm login is not a release
prerequisite. An npm owner can inspect the seven packages' trusted
publisher settings for GitHub owner `pocketstation-io`, repository `sdk-js`,
workflow filename `publish.yml`, no environment, and direct `npm publish`
permission. Existing hosted failure `42421183595` returned E404 on the first
0.1.8 native upload; its logs do not identify the exact trust or credential
cause. Local `npm whoami` does not verify GitHub OIDC publication access.
Use the existing authorized publishing arrangement; no local sign-in or new
credential configuration is required by this handoff.

## Qualify and publish the new source once

After the new source is merged, bind the actual clean release commit:

```sh
git fetch origin
git switch main
git pull --ff-only
release_commit=$(git rev-parse HEAD)
git status --short
gh run list --repo pocketstation-io/sdk-js --workflow qualify-distribution.yml --commit "$release_commit" --limit 5
```

Follow an existing matching run. Otherwise dispatch the maintained qualification
once and require all 38 jobs: root packaging, six native builds, 30 installed
Node consumers, and verification. The verifier requires every archive to name
the same source commit and SDK/Core versions; older Windows/Linux archives
cannot be relabeled. Build each native variant once and reuse its bytes across
the installed consumers. On unchanged source, rerun failed jobs only.

Download the successful `qualified-distributions` artifact and use
`tools/prepare-npm-release.py` to recompute qualification and bind its manifest
digest, source commit and run. Use `publish.yml` in verify-only mode first.
Create `v0.1.9` only at that qualified release commit and only when absent;
never move an existing tag. Dispatch the actual publisher with the same
qualification run and digest. The [publishing procedure](npm-publishing.md)
contains the maintained commands.

Require `complete: true`, all seven package receipts, matching public registry
integrities, a clean registry consumer, and the matching GitHub release before
calling publication complete. Retain actual remote URLs and archive hashes in
this guide after they exist. A pushed handoff is source delivery; it is not an
npm publication receipt, physical capture proof or a new platform claim.
