<!-- owner: Automata | zone: technical | purpose: identities usage: composing into Home Manager, editing secrets, development commands -->

# Identities — Operations

## Composition

Import sops-nix and the identities module, then switch identities on and
scope them by path:

```nix
identities = {
  shikanime.enable = true;
  gouv = {
    enable = true;
    git.condition = "gitpath:/home/shika/Source/Repos/github.com/cloud-pi-native";
  };
  automata = {
    enable = true;
    git.condition = "gitpath:/home/shika/Source/Repos/github.com/yohra-operator";
  };
};
```

Git fragments are written through `programs.git.includes`, so the condition
picks the identity per working directory.

## Secrets

- Encrypted values live in `secrets/<name>.enc.yaml`, encrypted with the repo
  age key.
- Edit: `sops secrets/<name>.enc.yaml`. The devenv shell ships SOPS.

## Development

```bash
direnv allow   # or: nix develop
nix fmt
nix flake check
```

Commit style: plain-text capitalized title, no conventional-commit prefix.
PRs use the org default template from `shikanime-labs/.github`; the repo
ships no local template.
