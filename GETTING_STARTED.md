# Getting Started

This guide is the public, portable setup path for `bondage`.

The intended trust chain is:

```text
shell name -> bondage -> [envchain] -> [nono] -> exact pinned tool
```

`bondage` is just the launcher. It does not install your tools, your
`nono` profiles, or your local `envchain` secrets for you.

## Why You Need It

The point is not aesthetic purity. The point is that coding agents are useful
but too dangerous to run loose with:

- live API keys and other secrets
- mutable dependency trees you did not meaningfully audit
- broad ambient environment access from your normal shell session

`bondage` does not solve acquisition-time trust. It does not make a bad npm
tree good. What it does do is force the launch boundary to become explicit:
exact artifact set, optional secret release, optional sandbox, exact argv.
The public inspection command is `bondage chain`; the older `bondage argv`
name still works as a compatibility alias.

This setup also leans on the OS where it makes sense. On macOS, that means
using Keychain as the real secret store and using OS-level signing identity
where available as part of approval and drift detection.

## What You Need

- `bondage`
- `nono`
- optionally `envchain-xtra` if a profile needs secret injection
- optionally `touchid-check` if a profile uses `touch_policy = prompt`
- your actual agent/tool artifacts in immutable versioned directories

## Install

Install the launcher:

```sh
brew tap nvk/tap
brew install nvk/tap/agent-bondage
```

That installs the `bondage` executable.

If you use an interactive Touch ID launch gate, install the helper too:

```sh
brew install nvk/tap/touchid-check
```

Install `nono` and any other local dependencies using your own preferred path.

## Recommended Layout

Keep three things separate:

1. tool artifacts
2. launcher config
3. shell convenience wrappers

One workable layout is:

```text
~/.config/bondage/bondage.conf
~/.bondage/tools/
~/.config/nono/profiles/
~/bin/
```

For shell startup itself, prefer tiny stable files in `$HOME` that source the
real repo-backed shell config when readable. Do not make your login shell depend
directly on a fragile repo symlink. A simple pattern is:

```sh
# ~/.zshrc
if [ -r "$HOME/src-repo/.dotfiles/zsh/.zshrc" ]; then
  . "$HOME/src-repo/.dotfiles/zsh/.zshrc"
elif [ -r "$HOME/src-repo/.dotfiles/ai/shell.zsh" ]; then
  . "$HOME/src-repo/.dotfiles/ai/shell.zsh"
fi
```

The launcher stack should survive a temporarily unreadable repo path without
dropping you onto raw binaries by accident.

Example artifact layout:

```text
~/.bondage/tools/codex/0.125.0/codex-aarch64-apple-darwin
~/.bondage/tools/pi/1.2.3/dist/cli.js
~/.bondage/tools/runtimes/node/22.12.0/bin/node
```

The point is to pin exact absolute paths, not PATH lookups or mutable global
installs.

## Config

Start from [`bondage.conf.example`](bondage.conf.example), then make your own
local config file.

Recommended location:

```sh
mkdir -p ~/.config/bondage
```

Then create `~/.config/bondage/bondage.conf` from the example in this
repository and edit it so it matches your machine.

`bondage` also supports a repo-local `./.bondage.conf` fallback. The user-level
config wins when it exists, so a random checkout does not silently replace your
normal launch policy. Use `./.bondage.conf` for project policy only when the
paths and fingerprints are actually portable for that checkout; otherwise keep
machine-specific pins in `~/.config/bondage/bondage.conf` or an explicit local
config path.

For the sandbox side, start from the matching JSON examples in
[`examples/nono/`](examples/nono/), then copy and rename only the profiles you
actually use into `~/.config/nono/profiles/`.

Important:

- use absolute paths
- fill in real fingerprints
- point `nono_profile_root` at your local profile directory
- point `tool_root` at your own immutable tool tree
- put shared recursive workspace grants in `nono_allow_dir` or `nono_read_dir`
- keep shared launch fragments in named defaults when they really are shared
- remove any profile you do not actually use
- replace the sample `nono` profile names if your local setup uses different names

The sample config is not meant to be copied unchanged.

Defaults are explicit, not ambient. A profile only consumes a defaults block
when it declares `inherits = name`. Use narrow names like `agent-nono`,
`codex-target`, or `pi-script-target`; avoid one giant catch-all defaults block.

## Upgrade Loop

The maintenance path should now be:

```sh
export BONDAGE_CONF="${BONDAGE_CONF:-$HOME/.config/bondage/bondage.conf}"

bondage --config "$BONDAGE_CONF" doctor
bondage --config "$BONDAGE_CONF" repair
bondage --config "$BONDAGE_CONF" verify codex
```

Use the commands narrowly:

- `doctor` checks the whole config and tells you what drifted
- `repair` shows routine upgrades, including pinned credential helpers such as
  `gh`, and asks for a typed `yes` on a terminal before applying them
- `repin-globals` only refreshes shared helpers like `nono`, `envchain`, and
  `touchid-check`
- `repin <profile>` refreshes the selected tool family and any matching sibling
  profiles that share the same pinned target, interpreter, or package root; if
  the pin came from a defaults block, `repin` rewrites that defaults block
- `verify` still fails closed, but when it recognizes a moved Homebrew version
  it now tells you which `repin` command to run

Run recovery from your normal terminal, using the same config as the launcher.
If a wrapper selects your config, use the exact repair command printed by the
helper failure or `doctor`. Repair checks files without running `gh auth token`,
envchain, or an agent. For credential helpers, `doctor` can spot the new active
Homebrew version before cleanup removes the old one. Changed hashes at an
existing path still require investigation.

If Homebrew leaves an old `nono` keg installed, a config pinned to that old
version can still look valid. After upgrading `nono`, clean up the old keg
before repinning globals:

```sh
brew upgrade nono
brew cleanup nono
bondage --config "$BONDAGE_CONF" repin-globals
bondage --config "$BONDAGE_CONF" status | grep 'nono: '
```

For registry-managed `nono` profile packs, update packs only after the `nono`
binary itself is upgraded. Older `nono` releases may reject newer profile
schemas.

```sh
nono list --installed
nono profile show "${NONO_PROFILE:-codex}" >/dev/null
```

## Machine-Specific vs Reusable

Reusable ideas:

- the config shape
- profile concepts like `base`, `-mid`, `-unsafe`, `-rawdog`
- pinning interpreter + entrypoint + package tree for JS tools
- using `envchain` only for profiles that actually need secret release
- using `nono` only as the sandbox layer

Machine-specific values:

- absolute paths
- fingerprints
- envchain namespaces
- Touch ID policy
- `nono` profile names
- local environment variables like `GH_TOKEN`

Treat the config as a local policy file, not a portable dotfile blob.

## Generate Fingerprints

Use `bondage` itself to generate the hashes you need:

```sh
bondage hash-file /absolute/path/to/tool
bondage hash-tree /absolute/path/to/package-root
```

Typical cases:

- native binary: `hash-file`
- script entrypoint: `hash-file`
- interpreter: `hash-file`
- JS package directory: `hash-tree`

After an upgrade, do not hand-edit versioned paths and hashes unless you are
recovering from something more broken than usual. Use:

```sh
bondage --config "$BONDAGE_CONF" doctor
bondage --config "$BONDAGE_CONF" repin-globals
bondage --config "$BONDAGE_CONF" repin codex
bondage --config "$BONDAGE_CONF" repin pi
```

`repin` rewrites the owning section in place, refreshes the hashes,
canonicalizes symlinked helper paths like Homebrew shims, follows moved
`Cellar/` or `Caskroom/` versions, and then re-verifies the result. For
inherited pins, the owning section may be `[defaults "..."]` instead of the
selected `[profile "..."]`.

## Verify Before Exec

Before wiring up shell wrappers, verify each profile explicitly:

```sh
bondage verify codex ~/.config/bondage/bondage.conf
bondage verify pi ~/.config/bondage/bondage.conf
```

Then inspect the launch chain:

```sh
bondage chain codex ~/.config/bondage/bondage.conf -- --help
bondage chain pi ~/.config/bondage/bondage.conf -- --help
```

If a tool needs stable startup flags, put them in `bondage.conf` with
repeatable `target_arg` entries instead of hiding them in shell wrappers:

```ini
[defaults "claude-auto"]
target_arg = --permission-mode
target_arg = auto

[defaults "codex-external-sandbox"]
target_arg = --dangerously-bypass-approvals-and-sandbox

[profile "codex"]
inherits = agent-nono,codex-target,codex-external-sandbox
```

`target_arg` values are appended after the verified target binary and before
whatever the user typed after `--`, so user passthrough args remain last.

Only after that should you use:

```sh
bondage exec codex ~/.config/bondage/bondage.conf -- --help
```

`exec` prints a compact launch summary before replacing itself with the target:
profile name, config path, envchain namespace, nono profile/grant counts, Touch
ID policy, and verified target. It does not print secret values. For scripts,
set `BONDAGE_QUIET=1` or `BONDAGE_LAUNCH_SUMMARY=0` to suppress that summary.

For ongoing maintenance, the upgrade loop should now be:

```sh
bondage --config "$BONDAGE_CONF" doctor
bondage --config "$BONDAGE_CONF" repin-globals
bondage --config "$BONDAGE_CONF" repin codex
bondage --config "$BONDAGE_CONF" verify codex
```

Only fall back to manual config edits if `repin` cannot infer the new path.

## Thin Shell Wrappers

Keep shell logic thin.

Good:

```sh
codex() { bondage --config ~/.config/bondage/bondage.conf exec codex -- "$@"; }
```

Bad:

- shell decides which binary is trusted
- shell decides whether Touch ID is required
- shell performs PATH-sensitive target resolution inside the trust boundary

If the shell starts growing real security logic again, the design is drifting.

If you keep multiple tiers, use explicit names that describe policy rather than
vibes. A practical split is:

- normal tier
- broader but still sandboxed tier like `*-unsafe`
- explicit no-sandbox tier like `*-rawdog`
- optional repair tier like `*-fix` for launcher and config maintenance

The repair tier is worth naming if you maintain a more complex local stack.

## Optional Pieces

### envchain

Use `envchain` only for profiles that need secret injection.

If a profile does not need secret release, prefer:

- `use_envchain = false`

### macOS Claude Code auth

If you use Claude Code on macOS with the normal Claude.ai web/OAuth login,
do not make your default Claude profile a no-Keychain profile.

Claude Code persists OAuth/API credentials in the macOS Keychain. If you
remove Keychain access from the normal Claude profile, you can end up
re-authenticating every new session.

Practical rule:

- normal Claude.ai/OAuth profile on macOS -> allow Keychain
- no-Keychain Claude profile -> reserve for API-key-only or experimental use

### nono

Use `nono` for the sandboxed tiers.

If you need an explicit escape hatch, make it obvious:

- `use_nono = false`
- separate profile name like `*-rawdog`

Do not confuse that with a looser-but-still-sandboxed profile.

### Touch ID

Use Touch ID only where you actually want an interactive local approval gate.

On macOS, install the helper with:

```sh
brew install nvk/tap/touchid-check
```

Then repin globals so `bondage` records the resolved Homebrew Cellar path and
fingerprint instead of the `/opt/homebrew/bin` symlink:

```sh
export BONDAGE_CONF="${BONDAGE_CONF:-$HOME/.config/bondage/bondage.conf}"
bondage --config "$BONDAGE_CONF" repin-globals
bondage --config "$BONDAGE_CONF" doctor
```

For a brand-new manual config, find the concrete helper path with
`brew list touchid-check | grep /bin/touchid-check` and hash that path. The
sample config keeps `touchid_fp = sha256:replace-me` until you repin or fill in
the concrete installed helper path.

If a profile does not need it, keep:

- `touch_policy = none`

## First Real Smoke Test

After the config is in place, a good first test is:

```sh
bondage status ~/.config/bondage/bondage.conf
bondage verify codex ~/.config/bondage/bondage.conf
bondage exec codex ~/.config/bondage/bondage.conf -- --help
```

If those work, then add your shell wrappers.

## After upgrades

Treat package-manager upgrades as launcher changes, not just tool updates.

Minimum post-upgrade checks:

```sh
export BONDAGE_CONF="${BONDAGE_CONF:-$HOME/.config/bondage/bondage.conf}"

bondage --config "$BONDAGE_CONF" doctor
bondage --config "$BONDAGE_CONF" repin-globals
bondage --config "$BONDAGE_CONF" verify codex
bondage --config "$BONDAGE_CONF" verify claude
bondage --config "$BONDAGE_CONF" chain codex -- --help
```

You can also run `bondage doctor --help` for the terminal version of this
upgrade troubleshooting loop. `doctor` is non-mutating; it prints exact
`suggest:` commands when it finds stale global helpers or profile pins.

Then open a fresh login shell and confirm your wrapper names still resolve to
the expected shell functions.

For sandboxed profiles, run non-doxing checks with the profile name rather than
copying local machine paths into documentation or tickets:

```sh
export NONO_PROFILE="${NONO_PROFILE:-codex}"

for path in \
  "$HOME/.ssh" \
  "$HOME/.npmrc" \
  "$HOME/.aws" \
  "$HOME/Library/Keychains"
do
  nono why --profile "$NONO_PROFILE" --path "$path" --op read
done

nono why --profile "$NONO_PROFILE" --path "$HOME/.config/nono/profiles" --op write
nono why --profile "$NONO_PROFILE" --path "$HOME/.config/nono/profile-drafts" --op write
```

Expected shape: secrets are denied, active profile writes are denied, and
`profile-drafts` is writable only for profiles that intentionally support the
draft-and-promote workflow.

If you use helper scripts for denial diagnostics or restart suggestions, test
those too. Paths with spaces, quotes, and punctuation are normal on macOS and
should be handled deliberately, not with naive whitespace splitting.
