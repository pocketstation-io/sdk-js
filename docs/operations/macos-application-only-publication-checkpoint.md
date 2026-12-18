# JavaScript 0.1.9: qualified and tagged; npm upload access required

Status on 15 December 2026 UTC: `PARTIAL`. The source is merged and tagged,
all archive qualification passed, and actual publication failed on its first
native upload. No 0.1.9 npm package was visible in the subsequent seven-package
registry check. This is not a completed release.

## Immutable release inputs

- Repository: `pocketstation-io/sdk-js`.
- Release commit: `4709d6c110f4cfd65a75780faa3de33283bd8be0`.
- Tag: `v0.1.9`, pointing directly to that release commit. Never move it.
- [Merged PR #24](https://github.com/pocketstation-io/sdk-js/pull/24).
- [Exact main source CI](https://github.com/pocketstation-io/sdk-js/actions/runs/49434325136): seven jobs passed.
- [Qualification](https://github.com/pocketstation-io/sdk-js/actions/runs/49439759475): all 38 jobs passed, including six native builds and 30 installed consumers.
- Qualified artifact ID: `16834936710`, name `qualified-distributions`.
- Release-manifest SHA-256: `cb9389a08cf0b2fc1139e656579b131110782f9f52c55bc7b4784b9e6165b794`.
- Prepared publish-plan SHA-256: `2918c4e700cce56e761eb10fb83f4d839daa83c40384fdb694530214f75f39f1`.
- [Hosted dry-run](https://github.com/pocketstation-io/sdk-js/actions/runs/49457986101): complete seven-package receipt passed.
- [Actual publisher, attempt 1](https://github.com/pocketstation-io/sdk-js/actions/runs/49458319988): failed; `complete: false`, zero package receipts.
- Failed publication receipt artifact ID: `16841996589`.

On 18 December 2026, publisher attempt 2 retried only the failed job after the
operator resumed the task. It again returned `E404` on the first native `PUT`.
The attempt-2 receipt artifact is `17242917512`; the original attempt-1 artifact
is retained separately. The package repository metadata matches
`pocketstation-io/sdk-js`, and the workflow retains `id-token: write`, hosted
runners and npm 11.9.0. A local read-only `npm trust list` request returned
`E401`, so this machine cannot inspect or repair the owner's trust settings.
These observations do not identify the exact owner-side trust mismatch. Further
publication retries require corrected npm authorization.

The official Core 1.1.18 archive checksum was independently verified as
`f530fa0f617e9f95f598095a35a396524887f9474757e45365d01dfe95e1217b`.
Local type/API/example/docs/notices/release-tool checks passed, including 23
README snippets. Runtime-only npm audit reported zero vulnerabilities.

## Actual upload failure and required access repair

npm returned `E404` on `PUT` for
`@pocketstation/native-darwin-arm64@0.1.9`, stating that the resource could not
be found or the publisher lacked permission. There was no successful-upload
confirmation. This differs from an accepted upload awaiting propagation.
The logs do not establish the exact account, token or trust cause. Do not
repeatedly retry an unchanged authorization failure.

An npm owner must verify that all seven packages authorize GitHub owner
`pocketstation-io`, repository `sdk-js`, workflow `publish.yml`, no environment,
and direct `npm publish`. A valid configured fallback token is another supported
route. The repository's `NODE_AUTH_TOKEN` metadata was last updated on
2026-10-27; presence and age do not establish validity. Local npm login does not
authenticate the hosted workflow. Never expose tokens or simulate hosted CI.
See [npm trusted publishing](https://docs.npmjs.com/trusted-publishers/).

After publication access is corrected, recheck all seven exact registry
versions. Accept an existing version only if its SHA-512 integrity matches the
qualified archive. Rerun only the failed publisher job, preserving these inputs:

```sh
gh run rerun 49458319988 --repo pocketstation-io/sdk-js --failed
```

Do not rebuild the archives, repeat qualification, move the tag, unpublish a
version or retry 0.1.8 as delivery of this correction. Require a successful
actual publisher receipt with `complete: true` and seven matching entries.

## Qualified archive SHA-256 values

| Package | SHA-256 |
| --- | --- |
| `@pocketstation/native-darwin-arm64` | `dfbf5aff747005bf059c7bcc6a945d3f2f1b43743afe5df86616c60554e143a6` |
| `@pocketstation/native-darwin-x64` | `609008ae22d7db74e83a98e205fee2fb2be6d48ce696fa1c2869b83f7414551f` |
| `@pocketstation/native-win32-arm64-msvc` | `aad6ce25c5b6d61a7949304d8d08188f23b11aa935b5b929426f901443cbe5ce` |
| `@pocketstation/native-win32-x64-msvc` | `a85f0316c79872f03a3adc89859fe1947940431f82f4a488c76ac9a927367597` |
| `@pocketstation/native-linux-arm64-gnu` | `7f5929cd1f4d66cd124615defc6c9a372c03d9c32e691de900ddffc7aa85ce6f` |
| `@pocketstation/native-linux-x64-gnu` | `1f2b4ea6c4db826bc74cece220976a3a1f8eae12f74ddf8fac6b63bc7df5d70c` |
| `pocketstation` | `a4313e34a87288411ab5124b05f415a8f97c6eb11daa59d32852de9b07c4d4d9` |

After publication, independently verify registry archive hashes and perform a
clean normal npm install. Check ESM/CommonJS/types, SDK 0.1.9, Core 1.1.18,
ordinary AEC unavailability and Session behavior. Then create the matching
GitHub release and update publication status and native lock entries. Capture
permissions, physical-device behavior and network performance remain separate
from the installed-component qualification. This checkpoint adds no release
source changes.
