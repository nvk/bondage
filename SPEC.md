# Bondage Core Spec

Canonical local design summary:

- C, not Rust
- simple config grammar
- exact absolute paths
- open first, verify, then execute
- fail closed
- shell aliases are convenience only
- inspectable launch chain before execution

Target execution chain:

```text
alias -> bondage -> envchain-xtra -> nono -> exact target
```

Planned phases:

1. MVP launcher
2. JS script + interpreter verification
3. package tree hashing
4. wrapper-parity launch config
5. bundle promotion pipeline

Key rules:

- no PATH lookups after verification starts
- no `/bin/sh -c`
- no security-critical shell glue
- no mutable global npm installs in the trusted path
- exact argv must support:
  - `envchain <namespace> <nono> wrap --profile <name> -- <target...>`
  - `envchain <namespace> <target...>`
  - `<nono> wrap --profile <name> -- <target...>`
  - direct `<target...>`
- repeatable `target_arg` values must be inserted after the verified target
  entrypoint and before user passthrough args
- config defaults must be explicit:
  - `[defaults "name"]` defines reusable profile keys
  - `inherits = name` opt-in applies defaults to a profile
  - profile-local scalar keys override inherited values
  - list keys append inherited values first, profile-local values second
  - no implicit global inheritance, includes, wildcards, or shell expansion
- `repin` and `doctor` must report the owning section for inherited pins
- `chain` is the public launch-chain inspection command; `argv` remains a
  compatibility alias
- `repair` batches drift fixes interactively: shows the full repin plan,
  requires a typed `yes` on a TTY, applies routine package-manager upgrades,
  and refuses same-version fingerprint changes (possible tampering), which
  stay manual via `repin` / `repin-globals` after investigation
- `exec` must print a compact prelaunch summary unless explicitly suppressed
- GPU access must be an explicit typed profile setting that emits
  `nono --allow-gpu`; Nono's profile remains the independent authorization gate
- config discovery must prefer explicit/user policy before repo-local fallback:
  explicit path, `BONDAGE_CONF`, user config, `./.bondage.conf`, then
  `./bondage.conf`

Implemented now:

- direct file hashing
- package tree hashing
- config rewrite + `repin` for versioned tool moves
- named config defaults with explicit profile inheritance
- ownership-aware `repin`/`doctor` for inherited target, interpreter, and package pins
- non-mutating `doctor` drift detection
- `repin-globals` for shared helper maintenance
- `chain` command with `argv` compatibility alias
- repo-local `./.bondage.conf` fallback
- compact `exec` launch summary with `BONDAGE_QUIET=1` /
  `BONDAGE_LAUNCH_SUMMARY=0` suppression
- exact argv construction
- optional `envchain`
- optional `nono`
- global nono profile-root expansion for explicit JSON profile paths
- `nono` flag injection
- typed `nono_allow_gpu` injection
- target argument injection for stable tool startup policy
- static env injection and command-derived env vars
- optional `env_command_fp = NAME=sha256:...` entries fingerprint-pin the
  helper binary executed by the matching `env_command = NAME=/absolute/cmd`;
  pinning requires unique names and exact coverage after inheritance;
  pinned helpers are audited without execution by `verify`, `doctor`, and
  `repair`, and re-hashed immediately before execution
- ownership-aware helper repair after terminal confirmation: discover the active
  `opt/<formula>` keg, require a newer canonical Cellar executable in the same
  formula and prefix, preserve arguments, and update each owning command/pin entry;
  existing-path hash changes and unresolved moves remain manual
- repair validates the proposed config before replacement, preserves config
  symlinks and permissions, and rejects config or helper changes during review
- Touch ID / local auth launch policy
- prelaunch directory creation
- `execve()` launch for native and script targets

Still intentionally deferred:

- bundle promotion pipeline
