# Runbook

Operational "how do I…" procedures for this repo: bring-up, routine maintenance,
troubleshooting, recovery, and validation. For the one-time setup quick-start see
[`README.md`](README.md); for repo layout and conventions aimed at Claude Code see
[`CLAUDE.md`](CLAUDE.md). Windows already has solid operational docs of its own
([`windows/README.md`](windows/README.md), [`windows/MAPPING.md`](windows/MAPPING.md)) — the
Windows sections below are short pointers into those rather than a restatement, to avoid drift.

## 1. Fresh machine bring-up

### macOS

```sh
git clone git@github.com:arvenkatachalam/dotfiles.git ~/dotfiles
cd ~/dotfiles/macos
./bootstrap.sh
```

`bootstrap.sh` installs Homebrew (if missing), runs `brew bundle`, installs the Ghostty terminfo
into `~/.terminfo` (so SSH sessions from Ghostty don't lose line editing), installs oh-my-zsh, then
**symlinks** every config under `macos/` to its live location (`~/.config/*`, `~/.zshrc`,
`~/.claude/*`). Anything it would overwrite is moved to `~/.dotfiles-backup/<timestamp>/` first —
see [§4 Recovery](#4-recovery--rollback). It's idempotent, safe to re-run.

Flags: `--no-casks` (formulae only, skips GUI apps/VS Code extensions/npm globals),
`--skip-packages` (redeploy configs only), `--skip-deploy` (install packages only), `--copy`
(copy instead of symlink).

Manual steps after bootstrap (the script prints these as "Next steps"):
- Restart the terminal (or `exec zsh`) to load zsh + starship.
- Set the terminal font to `JetBrainsMono Nerd Font` (Ghostty/Alacritty configs already do).
- Launch nvim once to let lazy.nvim + Mason install, then run `:checkhealth`.
- Start AeroSpace and grant it Accessibility permission (System Settings → Privacy & Security).

### Windows

Run `bootstrap.ps1` then `validate.ps1` — full detail in
[`windows/README.md`](windows/README.md#quick-start).

## 2. Routine maintenance

- **macOS package inventory** — after installing/removing Homebrew software, regenerate the
  Brewfile: `brew bundle dump --file=macos/Brewfile --force`.
- **Windows package inventory** — `scoop export > windows/scoop.json`,
  `winget export -o windows/winget.json`. These are snapshots only; `bootstrap.ps1`'s own inline
  package lists are authoritative (see [`windows/MAPPING.md`](windows/MAPPING.md)).
- **Redeploying after an edit** — macOS symlinks mean an edit to a tracked file is live
  immediately; if you bootstrapped with `--copy`, re-run `./bootstrap.sh --copy --skip-packages`
  to pick up changes. Windows copy-mode (no Developer Mode/admin) needs the same: re-run
  `bootstrap.ps1 -SkipPackages` after edits.
- **Neovim plugin updates** (identical on both OSes — `nvim/` is duplicated verbatim) — run
  `:Lazy sync` inside nvim. `lazy-lock.json` is gitignored (`**/nvim/lazy-lock.json`), so there's
  no commit step.
- **Keeping cross-platform configs in sync** — `nvim/`, `starship.toml`, `zellij/`, and
  `git/ignore` are intentionally duplicated (not symlinked) between `macos/` and `windows/`. An
  edit to one side needs the same edit applied to the other.
- **macOS statusline token files** — `statusline-command.sh` accumulates per-session token counts
  in `/tmp/claude_tokens_${PPID}`, which are never cleaned up automatically. Safe to
  `rm /tmp/claude_tokens_*` occasionally.

## 3. Troubleshooting known issues

- **macOS: broken `PYTHONPATH` in `zshrc`** — `macos/zshrc:94` reads
  `export PYTHONPATH="${PYTHONPATH}:Users/arjunv/Library/Pythons"`: missing leading `/` and a
  stale username, so it silently contributes a non-existent path. Documented here, not fixed.
- **macOS: `macos/zellij/config.kdl.bak`** — an untracked file with different keybinds than the
  tracked `config.kdl` (not present on the Windows side). Known drift; its disposition (keep,
  reconcile, delete) hasn't been decided.
- **macOS: `macos/nvim/README.md`** (and its duplicate at `windows/nvim/README.md`) — generic
  upstream AstroNvim **v5** template boilerplate, left over from scaffolding. It does not describe
  the actual v6 setup in `CLAUDE.md`'s "Two Neovim Configurations" section; treat it as stale, not
  authoritative.
- **macOS: dead `dotbot` entry in `macos/Brewfile:14`** — installed via Homebrew, but
  `bootstrap.sh` does its own symlink/backup/copy logic in bash and never invokes it; no
  `install.conf.yaml` exists anywhere in the repo. `windows/MAPPING.md`'s package table still
  lists `dotbot → bootstrap.ps1` as the macOS/Windows equivalence pair, which is misleading since
  neither side's bootstrap script actually uses dotbot. Vestigial; not wired up or removed here.
- **Windows** — see [`windows/MAPPING.md`'s Caveats](windows/MAPPING.md#caveats) for the Claude
  statusline `%USERPROFILE%` path issue, the Windows Terminal settings merge/backup behavior, the
  symlink-vs-copy fallback, and the GlazeWM v3 schema requirement.

## 4. Recovery / rollback

- **macOS** — `bootstrap.sh` moves anything it's about to overwrite to
  `~/.dotfiles-backup/<timestamp>/` (mirroring the relative path under `$HOME`) before symlinking
  or copying. To roll back a bad deploy, restore the file(s) from the most recent
  `~/.dotfiles-backup/` directory. Beyond that, the git history of this repo is the source of
  truth for any tracked config — re-copy or check out a prior revision of the file.
- **Windows copy-mode** — if an edited config isn't taking effect, you're likely in copy mode
  (no Developer Mode/admin); re-run `bootstrap.ps1` to redeploy. See
  [`windows/MAPPING.md`'s Caveats](windows/MAPPING.md#caveats).
- **Windows Terminal settings** — `windows-terminal/merge-wt-settings.ps1` backs up the live
  `settings.json` to `settings.json.bak` before merging, and restores it automatically if the
  merge fails.

## 5. Validation / health checks

- **Windows** — run `pwsh -File .\validate.ps1` (Tier 1, automated) from `windows/`, then the
  Tier 2 manual GUI checklist — both fully specified in
  [`windows/README.md`'s Validation section](windows/README.md#validation).
- **macOS** — there's no automated equivalent of `validate.ps1` today. Manual checklist:
  - [ ] Ghostty/Alacritty open with Catppuccin Mocha + JetBrainsMono Nerd Font, ~70% opacity.
  - [ ] New terminal sources `zshrc` cleanly (no errors); starship prompt renders.
  - [ ] `ls` shows lsd output; `vim` opens nvim; `Ctrl+t` / `Ctrl+r` trigger fzf.
  - [ ] **AeroSpace**: `alt+hjkl` focus, `alt+shift+hjkl` move, `alt+1-9` workspaces,
        `alt+shift+;` service mode.
  - [ ] `zellij`, `btop`, `cava`, `lazygit`, `yazi` launch.
  - [ ] Claude Code shows the Tokyo Night status line (user, cwd, git, model, context %, time).
  - [ ] `nvim` lazy.nvim/Mason finished installing; `:checkhealth` passes.

## 6. Appendix: where to look

| Need | File(s) |
|---|---|
| macOS package inventory | `macos/Brewfile` |
| Windows package inventory | `windows/scoop.json`, `windows/winget.json` |
| macOS → Windows tool/config mapping | `windows/MAPPING.md` |
| macOS bring-up/deploy logic | `macos/bootstrap.sh` |
| Windows bring-up/deploy logic | `windows/bootstrap.ps1` |
| Windows deploy-target table | `windows/README.md` |
| Windows automated validation | `windows/validate.ps1` |
