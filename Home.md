<!-- owner: Automata | zone: technical | purpose: wiki index for the identities Nix flake managing persona configs and sops secrets -->

# Identities

Nix flake modules that keep persona identity data in one place and emit small
config fragments for each tool: Git includes, jj config, ghstack, and glab. The
modules do **not** enable the VCS tools themselves — consumers enable
`programs.git` / `programs.jujutsu` and import these modules for the
fragments.

## Pages

- [Architecture](Architecture) — module layout, identities, option shape
- [Operations](Operations) — composition, secrets handling, development

## Contribution

Blank issues are disabled (`.github/ISSUE_TEMPLATE/config.yml`). Usage
questions go to
[manifests Discussions](https://github.com/shikanime-labs/manifests/discussions)
via the Question contact link.
