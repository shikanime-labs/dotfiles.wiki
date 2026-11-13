<!-- owner: Automata | zone: technical | purpose: dotfiles repo layout: inventory, role files and templates -->

# Dotfiles — Architecture

## Layout

Ansible layout, single role:

- `inventory/hosts.yaml` — workstations grouped by OS: darwin has telsha and
  kaltashar, windows has ishtar, linux is empty. The file sets
  `ansible_user: shika`
- `inventory/group_vars/`, `inventory/host_vars/` — per-OS file lists and
  per-host values. For example `hermes_soul_operator` selects the host SOUL
  profile
- `roles/dotfiles/tasks/main.yaml` — deployment tasks
- `roles/dotfiles/files/` — verbatim dotfiles: `ssh_config` with public host
  aliases for shikanime-labs/machines, `git-ignore`, `hermes_config.yaml`
  with no secrets, `soul-<host>.md`, `jj_config_windows.toml`, and the
  `claude/` and `dsh/` config
- `roles/dotfiles/templates/` — Jinja2: `hermes_env.j2` for the secrets env,
  `gitconfig.j2` for Windows vs unix identity and signing,
  `jj_config.toml.j2` for the SSH signing backend, `codex_config.toml.j2`,
  `zshrc.j2`, `zprofile.j2`, and `bash_profile.j2` for the darwin shells,
  `nix_conf.j2`, `syncthing_config.xml.j2`
- `playbooks/dotfiles.yaml` — the converge playbook for all hosts with the
  dotfiles role

## dsh patch layer

`roles/dotfiles/files/dsh/` holds one patch file per dsh profile
(`cordis-desktop.patch.yml`, `cordis-headless.patch.yml`). The playbook
copies each to `~/.dsh/profiles/<profile>/cordis.patch.yml`, where it is
applied after every bundle layer as a top-level array of loader patch
entries (id-targeted config overrides, disables, insert lists).

The `dsh-llm-pi-ai` inference provider rejects any route whose models are
not declared in the patch file: the model list is the supported mechanism,
not dynamic `/v1/models` discovery. When the inference gateway
(`https://inference.i.shikanime.studio/v1`) adds or removes a route, the
provider's `models:` list in both patch files must follow — ids byte-equal
to the gateway's route rules, each with its `contextWindow`. Recent
example: the Hetzner models (`Qwen/Qwen3.6-35B-A3B-FP8`, `Qwen3.8-27B`,
262,144-token context) were added and the decommissioned
`mistral/labs-leanstral-1-5` dropped in the same window.

## Shell Split Rationale

`zprofile.j2` runs once per login shell and owns the base environment: the
`~/.local/bin` and MacPorts `/opt/local` PATH entries, plus brew shellenv on
Apple Silicon only. `zshrc.j2` runs per interactive shell and holds
per-session tooling: the cargo, rd, and pnpm PATH entries and the direnv
hook. Login-only setup stays out of `.zshrc`, which avoids duplicate PATH
entries. `bash_profile.j2` mirrors `zprofile.j2`.
