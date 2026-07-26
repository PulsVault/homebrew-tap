# PulsVault Homebrew Tap

Homebrew formulae for [PulsVault](https://pulsvault.com) tools.

## Install

```bash
brew tap pulsvault/tap
brew install pulsvault
```

Or in one command:

```bash
brew install pulsvault/tap/pulsvault
```

Verify:

```bash
pulsvault version
```

## Upgrade

```bash
brew update
brew upgrade pulsvault
```

## What's here

| Formula | Description |
|---|---|
| [`pulsvault`](Formula/pulsvault.rb) | The PulsVault secrets CLI — read, write and rotate secrets from your shell and CI/CD |

Installing `pulsvault` also sets up shell completions for bash, zsh, and fish automatically.

## Supported platforms

| OS | amd64 | arm64 |
|----|-------|-------|
| macOS | ✅ | ✅ (Apple Silicon) |
| Linux | ✅ | use the install script — see below |

Homebrew on Linux is officially x86_64-only. On Linux arm64, install with:

```bash
curl -fsSL https://raw.githubusercontent.com/pulsvault/pulsvault-cli/main/install.sh | sh
```

## Uninstall

```bash
brew uninstall pulsvault
brew untap pulsvault/tap
```

Your configuration in `~/.pulsvault/` is left untouched. Remove it separately with
`rm -rf ~/.pulsvault` — note this deletes your saved API keys.

## Pinning an older version

This tap carries a single formula that always tracks the latest release; no versioned formulae are
published. To run a specific version, uninstall the Homebrew copy and use the install script:

```bash
brew uninstall pulsvault
curl -fsSL https://raw.githubusercontent.com/pulsvault/pulsvault-cli/main/install.sh \
  | sh -s -- --version X.Y.Z
```

## Note for maintainers

> **`Formula/pulsvault.rb` is generated — do not edit it by hand.**
>
> It is rewritten and pushed automatically by the PulsVault release pipeline on every release, with
> the new version and the SHA-256 of each published archive. Manual edits are overwritten on the
> next release.

## Links

- CLI releases & install guide — [github.com/pulsvault/pulsvault-cli](https://github.com/pulsvault/pulsvault-cli)
- Documentation — <https://docs.pulsvault.com>
- Support — support@pulsvault.com

---

The formulae in this repository are packaging metadata. The PulsVault CLI itself is proprietary
software — see the LICENSE included in each release archive.
