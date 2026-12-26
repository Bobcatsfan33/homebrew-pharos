# Pharos Homebrew tap

```sh
brew tap bobcatsfan33/pharos
brew trust bobcatsfan33/pharos
brew install pharos
pharos init && pharos demo
```

Homebrew 7 treats third-party taps as untrusted until you say otherwise. `brew install` will
warn and proceed without the trust step; `brew audit` refuses outright. Trusting a whole tap
covers its current and future formulae, so `brew trust --formula bobcatsfan33/pharos/pharos`
is the narrower option if you prefer it.

Installs the `pharos` executable that
[Bobcatsfan33/Pharos](https://github.com/Bobcatsfan33/Pharos) attaches to each `v*` GitHub
Release. It is one self-contained binary with the policy packs and judge models embedded, so it
needs neither Node nor npm, and nothing is fetched at run time.

## What you are trusting

Each release's `SHA256SUMS` is signed with a keyless Sigstore certificate bound to the
`cli-binaries.yml` workflow at that tag. The four `sha256` values in `Formula/pharos.rb` are
taken from that manifest, so Homebrew's own checksum check and the release signature agree.

To verify independently before installing:

```sh
gh release download v0.3.1 -R Bobcatsfan33/Pharos \
  --pattern 'SHA256SUMS' --pattern 'SHA256SUMS.sigstore.json'
cosign verify-blob --bundle SHA256SUMS.sigstore.json \
  --certificate-identity-regexp \
    'https://github.com/Bobcatsfan33/Pharos/.github/workflows/cli-binaries.yml@refs/tags/v0.3.1' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  SHA256SUMS
```

## Other install paths

The tap is a convenience. The primary path is the installer, which performs that Sigstore
verification for you:

```sh
curl --proto '=https' --tlsv1.2 -fsSL \
  https://raw.githubusercontent.com/Bobcatsfan33/Pharos/main/scripts/install.sh | sh
```

There is also a signed container image per release. See
[deploy/INSTALL.md](https://github.com/Bobcatsfan33/Pharos/blob/main/deploy/INSTALL.md).

## Updating

This formula is bumped by the Pharos release workflow. Issues belong on
[Bobcatsfan33/Pharos](https://github.com/Bobcatsfan33/Pharos/issues), not here.
