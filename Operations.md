<!-- owner: Automata | zone: technical | purpose: dotfiles operations: converge run, host registry, secrets handling -->

# Dotfiles — Operations

## Deployment

```sh
ansible-playbook -i inventory/hosts.yaml playbooks/dotfiles.yaml
```

## Hosts

| Host      | OS      | Operator | Archetype                     |
| --------- | ------- | -------- | ----------------------------- |
| telsha    | darwin  | 21O      | The Strict Guardian, ISTJ     |
| kaltashar | darwin  | 11O      | The Logistics Anchor, ISTJ    |
| ishtar    | windows | 17O      | The Flight-Bay Analyst, ESFJ  |

The `hermes_soul_operator` value in host_vars selects the SOUL profile by
filename `soul-<operator>.md`.

## Secrets

Hermes Agent secrets are injected via `hermes_env.j2` from the `hermes_env`
mapping supplied at runtime — never committed:

```sh
ansible-playbook ... --extra-vars @secrets.yaml
```

Keys include `DISCORD_BOT_TOKEN`, `DISCORD_ALLOWED_USERS`, `MATRIX_HOMESERVER`,
`API_SERVER_KEY`, `GOOGLE_API_KEY`, `GITHUB_TOKEN`, `DISCORD_HOME_CHANNEL`.
Never commit age, SSH, or GPG private key material.

## Workflow Notes

- `main` requires signed commits. Sign with an SSH or GPG key registered as a
  GitHub signing key.
- Plain `gh pr` flow — the org removed ghstack entirely.
- PRs use the org default template from `shikanime-labs/.github`; the repo
  ships no local template.
- Bot-authored PRs (Renovate, agent-generated): the reviewer takes the
  lead. The bot author never acts on review comments, so apply the verdict
  at review time — merge clean PRs, fix or close broken ones — instead of
  commenting and waiting. Canonical rule in `AGENTS.md` (GitHub PRs).
