# Ansible Setup

This directory contains the local workstation bootstrap for this repo.

## Files

- [`main.yaml`](main.yaml): playbook entrypoint (imports `devenv.yaml`)
- [`devenv.yaml`](devenv.yaml): local development machine roles
- [`production.ini`](production.ini): local inventory

## What it installs

The `devenv` playbook applies these roles:

| Role | Tag | What it does |
|------|-----|-------------|
| `brew` | `brew` | Homebrew formulae and casks |
| `git` | `git` | Global `~/.gitconfig` |
| `nodejs` | `nodejs` | nvm + Node.js LTS |
| `rust` | `rust` | rustup-init + stable Rust toolchain |
| `kitty` | `kitty` | Kitty terminal, zsh, oh-my-zsh, Powerlevel10k, Atkinson Hyperlegible Next, Meslo Nerd Font glyph fallback |
| `lazyvim` | `lazyvim` | LazyVim starter + Neovim Lua configs |
| `ai-agents` | `ai-agents` | Claude Code and Codex global configs, settings, and skills |

## Run it

From the repo root:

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
- `brew` installs development tools, CLI utilities, container/infra tooling, and GUI apps via Homebrew.
- `git` symlinks a global `~/.gitconfig` from the repo.
- `nodejs` downloads and runs the `nvm` install script, then installs the latest LTS release.
- `rust` installs `rustup-init` with Homebrew, then installs the stable Rust toolchain under `~/.cargo` and `~/.rustup`.
- `kitty` downloads external installers and fonts, changes the login shell to `zsh`, and symlinks kitty plus shell config into your home directory.
- `lazyvim` backs up existing Neovim state to `*.bak`, clones the LazyVim starter if needed, and symlinks the repo's Lua files into `~/.config/nvim`.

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
