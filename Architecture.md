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
`sops-nix.homeModules.default`.

## Personas

| Identity   | Role                        | Sops file                     | Output                                   |
| ---------- | --------------------------- | ----------------------------- | ---------------------------------------- |
| shikanime  | primary, Shikanime Studio   | `secrets/shikanime.enc.yaml`  | git includes, `jj/conf.d/shikanime.toml`, ghstack, glab |
| gouv       | government                  | `secrets/gouv.enc.yaml`       | git includes, `jj/conf.d/gouv.toml`      |
| automata   | YoRHa operator `yorha-automata` | `secrets/automata.enc.yaml` | git includes, `jj/conf.d/automata.toml` |

Each identity declares its own sops secrets: name, email, GPG key, and SSH
signing key. The shikanime identity also declares GitHub and GitLab tokens.
Each identity generates includable fragments via sops templates. SSH signing
is fixed by the modules.

## Option Shape

- `identities.enable` — global toggle
- `identities.<name>.enable` — per-identity toggle
- `identities.<name>.git.enable` / `.jj.enable` — per-tool output control
- `identities.<name>.git.condition` — Git include condition for
  path-scoped identity switching
- `identities.<name>.git.extraConfig` / `.jj.extraConfig` — merged into the
  generated config
- `identities.shikanime.ghstack.*` / `.glab.*` — global defaults for those
  tools. The module fixes the host and token fields

Design inspired by Catppuccin/nix.
