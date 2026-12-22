# t3code-cn-build

Builds the private fork `jieyuexing/t3code-cn` on GitHub-hosted runners and publishes its `cn-v<version>` Releases here, in this public repository. Clients download from `https://github.com/jieyuexing/t3code-cn-build/releases`.

The fork keeps GitHub Actions disabled, because enabling them would also run every upstream workflow it inherits. This repository holds only the build workflow and checks out the fork at the commit you give it.

## What `build.yml` does

| Job | Runner | Output |
| --- | --- | --- |
| `dmg` | macos-26 | `T3-Code-V-arm64.dmg`, audited read-only |
| `archives` | ubuntu-24.04 | `t3-V-linux-x64.tar.gz` and `t3-V-win32-x64.zip`, Linux smoke |
| `windows-smoke` | windows-2025 | Windows CLI smoke receipt |
| `publish` | ubuntu-24.04 | `cn-vV` Release in this repository via `scripts/release-desktop-cn.mjs` |

The publisher re-checks every candidate and receipt against a clean checkout, and the commit must equal the fork's `main`. The `cn-vV` tag lands on this repository's default branch HEAD, since fork commits do not exist here; the fork commit is recorded in the Release body and in `PROVENANCE.json` (`source.repository`, `source.commit`). With `publish` off it only does a dry run, which still fails if `cn-vV` is already published. The run title starts with `发布` (publish on) or `试运行` (publish off); the daily sync check ignores the latter. With `publish` on, every job first checks what the publisher would refuse anyway: the commit is not the fork's `main`, or `cn-vV` is already published or tagged here. Such a run fails within seconds instead of after the builds. Run artifacts are kept for 1 day and deleted once the Release is published.

Each job fetches the fork in full (no partial clone) in a step that alone holds the fork token; dependency install and build steps never see it and nothing is left in `.git/config`. The `publish` job installs no dependencies, so its publisher step also gets the token, only for `git ls-remote` of the fork's `main`.

The Windows NSIS installer is not built. Packages are unsigned, so macOS and Windows ask for confirmation the first time they open.

## Run

```sh
gh workflow run build.yml -R jieyuexing/t3code-cn-build \
  -f commit=<main SHA> -f nightly_tag=<v…-nightly.…> -f publish=true
```

The Release is created with this repository's own `github.token` (`contents: write` on the `publish` job). Reading the private fork uses the repository secret `T3CODE_ZH_RELEASE_TOKEN`, a fine-grained token limited to `jieyuexing/t3code-cn`; it only needs Contents read. When it expires every job fails at checkout with a 401; replace it with `gh secret set T3CODE_ZH_RELEASE_TOKEN -R jieyuexing/t3code-cn-build`.
