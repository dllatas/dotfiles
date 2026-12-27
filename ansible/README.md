# Ansible Setup

This directory contains the local workstation bootstrap for this repo.

Supported: macOS, and Ubuntu 26.04-based systems such as Linux Mint 27. Older bases (Mint 22.x) are not supported: they have no `postgresql-18`.

## Files

- [`main.yaml`](main.yaml): playbook entrypoint (imports `devenv.yaml`)
- [`devenv.yaml`](devenv.yaml): local development machine roles
- [`production.ini`](production.ini): local inventory

## What it installs

The `devenv` playbook applies these roles:

| Role | Tag | What it does |
|------|-----|-------------|
| `brew` | `brew` | Homebrew formulae and casks (macOS) |
| `linux` | `linux` | apt, vendor apt repo and pinned release packages (Ubuntu-based) |
| `git` | `git` | Global `~/.gitconfig` |
| `nodejs` | `nodejs` | nvm + Node.js LTS |
| `rust` | `rust` | rustup-init (macOS) or apt `rustup` (Linux) + stable Rust toolchain |
| `kitty` | `kitty` | Kitty terminal, zsh, oh-my-zsh, Powerlevel10k, Atkinson Hyperlegible Next, Meslo Nerd Font glyph fallback (fonts on macOS only) |
| `lazyvim` | `lazyvim` | LazyVim starter + Neovim Lua configs |
| `ai-agents` | `ai-agents` | Claude Code and Codex global configs, settings, and skills |

## Run it

From the repo root, on macOS (for Linux see [Linux](#linux)):

```bash
# Full bootstrap
ansible-playbook -i ansible/production.ini ansible/main.yaml

# Single role
ansible-playbook -i ansible/production.ini ansible/main.yaml --tags ai-agents

# Rust toolchain only
ansible-playbook -i ansible/production.ini ansible/main.yaml --tags rust

# Dry run
ansible-playbook -i ansible/production.ini ansible/main.yaml --check
```

The playbook detects the current user automatically via Ansible facts (`ansible_facts['user_id']`, `ansible_facts['env']['HOME']`), so no per-machine edits are needed.

## What to expect

- The inventory targets `127.0.0.1` with `ansible_connection=local`, so this configures the current machine directly.
- `brew` (macOS) installs development tools, CLI utilities, container/infra tooling, and GUI apps via Homebrew.
- `linux` (Ubuntu-based) installs the command-line tools listed under [Linux](#linux).
- `git` symlinks a global `~/.gitconfig` from the repo.
- `nodejs` downloads and runs the `nvm` install script, then installs the latest LTS release.
- `rust` installs `rustup-init` with Homebrew (macOS) or `rustup` with apt (Linux), then installs the stable Rust toolchain.
- `kitty` installs kitty (upstream installer on macOS, apt on Linux), downloads oh-my-zsh and Powerlevel10k, changes the login shell to `zsh`, and symlinks kitty plus shell config into your home directory.
- `lazyvim` backs up existing Neovim state to `*.bak`, clones the LazyVim starter if needed, and symlinks the repo's Lua files into `~/.config/nvim`.

## Linux

Assumes a fresh machine. Vendor apt repositories added by hand earlier (gh, helm, kubectl and so on) can conflict with the ones the playbook adds.

### Prerequisites

```bash
sudo apt update && sudo apt install -y git ansible
git clone <repo-url> dotfiles && cd dotfiles
```

Install the full `ansible` package. Keep the clone in place: the config files are symlinks into it.

### Commands

```bash
# Full setup
ansible-playbook -i ansible/production.ini ansible/main.yaml -K

# Worker setup: a machine without a desktop
ansible-playbook -i ansible/production.ini ansible/main.yaml -K -e worker=true
```

Run as your own user, never under `sudo`. `-K` (`--ask-become-pass`) prompts for the sudo password; none is stored. It is also needed with `--tags linux`, `rust` or `kitty`.

| | Worker setup |
|---|---|
| Roles | `linux`, `git`, `nodejs`, `ai-agents` |
| Includes | git, git-lfs, gh, jq, ripgrep, Docker, kubectl, helm, PostgreSQL server binaries, Go, uv, rtk, Claude Code and its sandbox, Node.js (nvm), Claude Code and Codex configs |
| Leaves out | `rust`, `kitty`, `lazyvim` roles, every other package marked "No" below, desktop apps and fonts |

### Package sources

Every Homebrew formula and cask of the `brew` role, plus `rustup-init` from the `rust` role. Versions are those pinned in [`roles/linux/defaults/main.yaml`](roles/linux/defaults/main.yaml); update them there by hand, together with their checksums.

| Homebrew name | Type | Linux source | Workers |
|---|---|---|---|
| `git` | formula | apt | Yes |
| `gh` | formula | vendor apt repo (GitHub CLI) | Yes |
| `go` | formula | pinned release 1.27.5 | Yes |
| `pyenv` | formula | apt | No |
| `bash` | formula | apt | No |
| `zsh` | formula | apt | No |
| `neovim` | formula | pinned release 0.13.0 | No |
| `bat` | formula | apt (`batcat`, linked as `bat`) | No |
| `coreutils` | formula | apt | No |
| `frpc` | formula | pinned release 0.72.1 | No |
| `fzf` | formula | apt | No |
| `gnupg` | formula | apt | No |
| `jq` | formula | apt | Yes |
| `ripgrep` | formula | apt | Yes |
| `tlrc` | formula | apt `tealdeer` (a different `tldr` client) | No |
| `watch` | formula | apt `procps` | No |
| `dive` | formula | pinned release 0.13.1 | No |
| `helm` | formula | vendor apt repo (Helm) | Yes |
| `k9s` | formula | pinned release 0.60.0 | No |
| `kubescape` | formula | pinned release 4.0.23 | No |
| `kubernetes-cli` | formula | vendor apt repo (Kubernetes v1.38), `kubectl` | Yes |
| `lima` | formula | Skipped: only used to host Linux VMs on macOS | No |
| `ansible` | formula | apt (also the prerequisite above, so workers have it) | No |
| `argocd` | formula | pinned release 3.6.7 | No |
| `opentofu` | formula | vendor apt repo (OpenTofu), `tofu` | No |
| `hashicorp/tap/vault` | formula | vendor apt repo (HashiCorp) | No |
| `tailscale` | formula | vendor apt repo (Tailscale) | No |
| `Arthur-Ficial/tap/apfel` | formula | Skipped: needs Apple Intelligence | No |
| `claude-code` | formula | vendor apt repo (Claude Code) | Yes |
| `rtk` | formula | pinned release 1.4.0 | Yes |
| `llmfit` | formula | pinned release 1.1.27 | No |
| `ollama` | formula | pinned release 0.40.26 (binary only, no service, large download) | No |
| `uv` | formula | pinned release 0.14.0 | Yes |
| `hugo` | formula | apt | No |
| `rustup-init` | formula (`rust` role) | apt `rustup` | No |
| `firefox` | cask | Skipped: optional desktop app | No |
| `google-chrome` | cask | Skipped: optional desktop app | No |
| `docker-desktop` | cask | Skipped: Docker Engine from apt instead (below) | No |
| `utm` | cask | Skipped: optional desktop app | No |
| `discord` | cask | Skipped: optional desktop app | No |
| `slack` | cask | Skipped: optional desktop app | No |
| `chatgpt` | cask | Skipped: optional desktop app | No |
| `claude` | cask | Skipped: optional desktop app | No |
| `codex` | cask | Skipped: casks are not installed (the Codex config is still set up) | No |
| `bitwarden` | cask | Skipped: optional desktop app | No |
| `protonvpn` | cask | Skipped: optional desktop app | No |
| `font-atkinson-hyperlegible-next` | cask | Skipped: font | No |
| `font-meslo-lg-nerd-font` | cask | Skipped: font | No |
| `rectangle` | cask | Skipped: optional desktop app | No |
| `vlc` | cask | Skipped: optional desktop app | No |
| `db-browser-for-sqlite` | cask | Skipped: optional desktop app | No |

Linux-only extras:

| Package | Source | Workers |
|---|---|---|
| Docker Engine (`docker.io`, `docker-buildx`, `docker-compose-v2`) | Ubuntu apt | Yes |
| PostgreSQL 18 server (`postgresql-18`, `postgresql-common`); `initdb`, `pg_ctl`, `postgres` linked onto `PATH`; no default cluster | apt | Yes |
| `git-lfs` | apt | Yes |
| `bubblewrap`, `socat` (Claude Code sandbox) | apt | Yes |
| `ca-certificates`, `curl`, `libatomic1`, `python3-debian` | apt | Yes |
| `kitty` (`kitty` role) | apt | No |
| `build-essential`, `python3-venv`, `unzip` (LazyVim), `zstd` (unpacks Ollama) | apt | No |

### After the run

- `gh auth login`: the shared gitconfig uses `gh` for GitHub HTTPS credentials.
- `claude auth login`: sign in to Claude Code.
- Full setup: `sudo tailscale up` to join the tailnet (the Tailscale package already starts `tailscaled`).
- Log out and back in: full setup for the `zsh` login shell, worker setup for `docker` group membership.

### Good to know

- Workers: your user is added to the `docker` group, which is root-equivalent. The full setup does not do this, so use `sudo docker` there.
- Claude Code sandbox: on systems with AppArmor enabled, Claude Code gets a private copy of `bwrap` with its own AppArmor profile. Members of your user's group can use that copy to create user namespaces, and it picks up `bubblewrap` updates only when the playbook runs again.
- Node.js comes from nvm, so it is on `PATH` only in interactive shells.
- Ollama has no service; start it with `ollama serve`.
- kitty: the `cmd+` mappings mean Super on Linux, and the configured fonts are not installed.
- The first Neovim launch may show a one-off tree-sitter message.

## AI Agent Config

The `ai-agents` role installs these global files:

- `ai/claude/CLAUDE.md` as `~/.claude/CLAUDE.md`
- `ai/claude/RTK.md` as `~/.claude/RTK.md`
- `ai/claude/settings.json` as `~/.claude/settings.json`
- Claude skill directories symlinked under `~/.claude/skills/` (claude-init, write-commits, create-pr, update-docs, tdd, deploy-netcup-app, create-argocd-app, create-ci-pipeline, stylist, wardrobe, outfit-review)
- `ai/codex/AGENTS.md` as `~/.codex/AGENTS.md`
- `ai/codex/RTK.md` as `~/.codex/RTK.md`
- Codex skill directories symlinked under `~/.agents/skills/` (codex-init, write-commits, create-pr, update-docs, tdd, deploy-netcup-app, create-argocd-app, create-ci-pipeline, stylist, wardrobe, outfit-review)

For Codex user config, the role seeds `ai/codex/config.toml` into `~/.codex/config.toml` when that file does not already exist. If already present, the role reconciles the tracked stable defaults while preserving local `[projects]` trust settings.

For Codex command approvals, the role preserves existing local rules in `~/.codex/rules/default.rules` while adding prefix approvals for read-only Kubernetes inspection commands: `kubectl get`, `kubectl describe`, `kubectl logs`, and `kubectl top`, plus the same commands through `rtk kubectl`. Mutating or interactive Kubernetes commands such as `kubectl apply`, `kubectl delete`, `kubectl exec`, and `kubectl port-forward` are not pre-approved.

The tracked Claude settings are tuned to reduce routine permission prompts while keeping high-risk commands behind approval. They set `permissions.defaultMode` to `acceptEdits`, enable Claude's Bash sandbox with automatic approval for sandboxed commands, allow common read-only and test/build commands including `ollama list` plus read-only Kubernetes inspection commands such as `kubectl get`, `kubectl describe`, `kubectl logs`, and `kubectl top`, and keep destructive or environment-changing commands such as `git push`, `git reset`, package installs, Docker, mutating or interactive Kubernetes commands such as `kubectl apply`, `kubectl delete`, `kubectl exec`, and `kubectl port-forward`, Terraform, and Homebrew behind prompts.

See the [main README](../README.md) for full Claude and Codex setup notes.
