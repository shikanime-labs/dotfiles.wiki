<!-- owner: Automata | zone: technical | purpose: dotfiles repo layout: inventory, role files and templates -->

# Dotfiles — Architecture

Ansible layout, single role:

- `inventory/hosts.yaml` — workstations grouped by OS: darwin (telsha,
  kaltashar), windows (ishtar), linux (empty); `ansible_user: shika`
- `inventory/group_vars/`, `inventory/host_vars/` — per-OS file lists and
  per-host values (e.g. `hermes_soul_operator` selecting the host SOUL
  profile)
- `roles/dotfiles/tasks/main.yaml` — deployment tasks
- `roles/dotfiles/files/` — verbatim dotfiles: `ssh_config` (public host
  aliases for shikanime-labs/machines), `git-ignore`, `hermes_config.yaml`
  (no secrets), `soul-<host>.md`, `jj_config_windows.toml`, `claude/` and
  `dsh/` config
- `roles/dotfiles/templates/` — Jinja2: `hermes_env.j2` (secrets env),
  `gitconfig.j2` (Windows vs unix identity/signing), `jj_config.toml.j2`
  (SSH signing backend), `codex_config.toml.j2`, `zshrc.j2`/`zprofile.j2`/
  `bash_profile.j2` (darwin shells), `nix_conf.j2`, `syncthing_config.xml.j2`
- `playbooks/dotfiles.yaml` — the converge playbook (hosts: all, role:
  dotfiles)

## Shell split rationale

`zprofile.j2` runs once per login shell and owns the base environment
(`~/.local/bin`, MacPorts `/opt/local` PATH; brew shellenv on Apple Silicon
only). `zshrc.j2` runs per interactive shell and holds per-session tooling
(cargo/rd/pnpm PATH, direnv hook). Keeping login-only setup out of `.zshrc`
avoids duplicate PATH entries; `bash_profile.j2` mirrors `zprofile.j2`.
