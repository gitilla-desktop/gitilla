<p align="center">
  <img src="public/gitilla.svg" alt="Gitilla logo" width="84" height="84" />
</p>

<h1 align="center">Gitilla</h1>

<p align="center">
  <strong>A desktop Git client for people who live in the commit graph.</strong><br />
  Stage individual lines, resolve conflicts side by side, automate repeatable Git workflows, and monitor GitLab pipelines.<br />
  Native Tauri 2 + Rust desktop app — free and open source for macOS, Windows, and Linux.
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="website/assets/screenshots/graph-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="website/assets/screenshots/graph-light.png" />
    <img src="website/assets/screenshots/graph-dark.png" alt="Gitilla main workspace showing a multi-lane commit graph, local branches, tags, worktrees, and staged/unstaged changes" width="100%" />
  </picture>
</p>

---

## Install

[View all releases](../../releases)

| Platform | Download | Run |
|----------|----------|-----|
| **Windows x64** | [Gitilla-Windows-x64.7z](../../releases) | Run installer → launch Gitilla |
| **Linux x64** | [Gitilla-Linux-x64.run](../../releases) | `chmod +x` → run installer |
| **macOS Apple Silicon** | [Gitilla-macOS-aarch64.dmg](../../releases) | Open DMG → drag to Applications |
| **macOS Intel** | [Gitilla-macOS-x64.dmg](../../releases) | Open DMG → drag to Applications |

Once installed, Gitilla checks GitHub Releases on your chosen schedule (Settings → **About**), verifies the cryptographic signature of each update package before installation, and lets you update in-app.

> **Note on OS code-signing:** Gitilla verifies the cryptographic signature of each in-app update package, while macOS Developer ID notarization and Windows Authenticode publisher certificates are not yet configured. Always verify downloads come from `github.com/gitilla/gitilla` before overriding OS warnings.
> - **macOS:** if you download a `.dmg` from a browser and Gatekeeper warns on first launch, move `Gitilla.app` to `/Applications` and choose **Open Anyway** in **System Settings → Privacy & Security**.
> - **Windows:** click **More info → Run anyway** on the Windows SmartScreen prompt.

### Runtime requirements

- [`git`](https://git-scm.com/) available in your `PATH`.

---

## What you can do

### Stage, unstage, and discard individual lines

Inspect changes inline, side by side, or by hunk with syntax highlighting. Click or `Shift`-click gutter markers to stage, unstage, or discard exact lines — across modified, added, deleted, and untracked files. Switch between flat list and folder tree views (including inside commits and stashes), stage entire folders, or edit working-tree files right in the built-in editor.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="website/assets/screenshots/staging-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="website/assets/screenshots/staging-light.png" />
    <img src="website/assets/screenshots/staging-dark.png" alt="Gitilla split diff view with individual lines selected for line-level staging and discard" width="100%" />
  </picture>
</p>

### Resolve merge conflicts side by side

Compare current and incoming changes in an A/B conflict workspace with per-block and per-line picks, live editable merged output, progress tracking, search, undo/redo, maximize mode, and quick navigation (`Alt+↓` / `Alt+↑`) to jump straight to the next unresolved conflict.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="website/assets/screenshots/conflict-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="website/assets/screenshots/conflict-light.png" />
    <img src="website/assets/screenshots/conflict-dark.png" alt="Gitilla built-in side-by-side merge conflict resolver with live merged output" width="100%" />
  </picture>
</p>

### Inspect GitLab pipelines with desktop notifications

View GitLab CI pipelines as a stage flow graph, stream ANSI-colored live job logs, trigger/retry/cancel jobs, fork projects, and check out merge requests. Arm the **notification bell** (or enable auto-watch on push) to monitor pipelines in the background and receive native macOS, Windows, and Linux alerts when a build finishes or fails.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="website/assets/screenshots/gitlab-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="website/assets/screenshots/gitlab-light.png" />
    <img src="website/assets/screenshots/gitlab-dark.png" alt="Gitilla GitLab pipelines stage flow graph with ANSI job log console and notification bell" width="100%" />
  </picture>
</p>

### Automate repeatable flows with Gitilla Workflows

Turn multi-branch release trains (such as `dev → staging → main + Tag`) into reusable visual workflows with 7 typed steps: **Promote branch**, **Fetch**, **Checkout**, **Merge**, **Push**, **Create & push Tag** (with SemVer suggestions), and **Local command**. Every run starts with a **pre-flight dry-run preview** showing commit counts, fast-forward eligibility, auto-stash guardrails, and explicit approval for commands in team-shared `.gitilla/workflows.json` files. If a merge hits conflicts, the workflow pauses cleanly into the conflict tool and resumes when resolved.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="website/assets/screenshots/workflows-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="website/assets/screenshots/workflows-light.png" />
    <img src="website/assets/screenshots/workflows-dark.png" alt="Gitilla Workflows pre-flight dry-run preview showing commit counts, fast-forward checks, and SemVer tag suggestions" width="100%" />
  </picture>
</p>

---

## More features

- **Commit graph & history:** deterministic per-branch lane colors, WIP summary, ahead/behind sync counters, branch folders, drag-to-merge, interactive rebase, cherry-pick, squash, reword, revert, reset, tags, and stashes.
- **Session Undo & Redo:** reverse local Git operations started from Gitilla (commits, amends, checkouts, resets, merges, rebases, tags, stashes) with explicit confirmation before touching pushed history.
- **Multi-repository workflows:** repository tabs, repository groups with batch fetch/pull, linked worktree management, integrated PTY terminal tabs, background clone progress, and an activity diagnostics log.
- **Command palette & keyboard navigation:** fuzzy command palette (`Cmd/Ctrl+P`) with `@` branch search, `#` full-history commit search, and full keyboard shortcuts (`?`).
- **12 built-in themes & localization:** Automatic OS appearance plus Gitilla, GitHub Dark/Light, Dracula, Nord, Catppuccin (Latte, Frappé, Macchiato, Mocha), Gruvbox Dark/Light, and Tokyo Night — with zoom controls and English/Italian UI.
- **Optional AI assistance (off by default):** generate commit messages, split changes with Commit Composer, and explain commits using **Codex CLI**, **OpenRouter** (key stored in the OS keychain), or **Antigravity (`agy`)**.

---

## Optional integrations

- **GitLab pipelines & merge requests:** install [GitLab CLI (`glab`)](https://docs.gitlab.com/cli/), authenticate with `glab auth login`, and link your instance in **Settings → GitLab**.
- **AI commit tools:** configure your preferred provider in **Settings → Commit and push**:
  - **OpenRouter:** paste an API key (saved in your OS keychain) or set `OPENROUTER_API_KEY`.
  - **Codex:** install the Codex CLI and run `codex login`.
  - **Antigravity:** install the `agy` CLI and sign in via terminal.

---

## License

Gitilla is licensed under the GNU General Public License v3.0.
