<!-- owner: Automata | zone: technical | purpose: identities module layout, the three personas, and option design -->

# Identities — Architecture

## Layout

```
modules/home/
├── default.nix        # aggregator — imports all identities
├── identities.nix     # top-level options (global toggle, git/jj/glab)
├── shikanime.nix      # primary identity (sops + git + jj + glab)
├── gouv.nix           # government identity (sops + git + jj)
├── automata.nix       # YoRHa operator identity (sops + git + jj)
└── lib.nix            # sops template helpers
```

Consumers import `identities.homeModules.default` alongside
`sops-nix.homeModules.default`. The full usage snippet, options reference and
file tree are canonical in `docs/identities.md` in the repository — read it
before changing module options or adding an identity.

## Personas

| Identity   | Role                        | Sops file                     | Output                                   |
| ---------- | --------------------------- | ----------------------------- | ---------------------------------------- |
| shikanime  | primary, Shikanime Studio   | `secrets/shikanime.enc.yaml`  | git includes, `jj/conf.d/shikanime.toml`, ghstack, glab |
| gouv       | government                  | `secrets/gouv.enc.yaml`       | git includes, `jj/conf.d/gouv.toml`      |
| automata   | YoRHa operator `yorha-automata` | `secrets/automata.enc.yaml` | git includes, `jj/conf.d/automata.toml` |

Each identity declares its own sops secrets: name, email, GPG key, and SSH
signing key. The shikanime identity also declares GitHub and GitLab tokens.
Each identity generates includable fragments via sops templates. The git and
jj templates receive the signing key as the **path** to the sops-rendered
secret file (`config.sops.secrets.<identity>-ssh-signing-key.path`), not the
secret contents — git (`gpg.format=ssh`) and jj (`signing.backend=ssh`) both
expect a file path. The stored secret value must be an OpenSSH **private**
key blob; verify with `ssh-keygen -y` against the public key registered on
the matching account.

## Option Shape

Top level (`modules/home/identities.nix`):

- `identities.enable` — global toggle
- `identities.autoEnable` — default-on toggle that derives the per-tool
  defaults below from `programs.git.enable` / `programs.jujutsu.enable`
- `identities.<git|jj|ghstack|glab>.enable` / `.extraConfig` — per-tool
  defaults for all enabled identities

Per identity (`modules/home/<name>.nix`):

- `identities.<name>.enable` — per-identity toggle
- `identities.<name>.git.enable` / `.jj.enable` — per-tool output control
- `identities.<name>.git.condition` — Git include condition for
  path-scoped identity switching
- `identities.<name>.git.extraConfig` / `.jj.extraConfig` — merged into the
  generated config
- `identities.<name>.ghstack.*` / `.glab.*` — per-identity config for those
  tools. The module fixes the host and token fields

Design inspired by Catppuccin/nix.
