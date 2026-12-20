# tokrim (`tkr`) - Technical User Guide

This guide holds the full technical reference for **tokrim (`tkr`)**, including installation options, agent wiring, cleaner pipelines, environment variables, the Windows cloud-build workflow, and known limits.

For a simple, plain-English overview and real project benchmark stats, see the main **[README](../README.md)**.

---

## Install

### Option A: Windows 11 Cloud Build (No Local Rust Needed - This Fork)

This fork includes a manual GitHub Actions workflow (`.github/workflows/build-windows.yml`) that compiles `tkr.exe` for Windows x64 in the cloud with `cargo test --locked` and generates `SHA256SUMS.txt`.

1. On GitHub, open **Actions** -> **Build Windows (Manual Cloud Compile)** -> click **Run workflow**.
2. Download the `tkr-windows-x64` zip artifact from the completed run.
3. Run the local Windows installer (`install-local.ps1`, kept outside the git clone in `tokrim-local` to keep upstream pulls conflict-free):
   ```powershell
   powershell -ExecutionPolicy Bypass -File "D:\Documents\Current Documents\Plugins\tokrim-local\install-local.ps1" -ZipPath "$env:USERPROFILE\Downloads\tkr-windows-x64.zip" -AddGeminiRule
   ```
   *(Pass `-AddClaudeRule` as well to add the same two-line no-hook rule to `~/.claude/CLAUDE.md`.)*

### Option B: Upstream Install Methods

#### Homebrew (macOS & Linux)

```bash
brew install devxdh/tap/tkr
```

#### Cargo (crates.io)

```bash
cargo install tokrim
```

#### Install Scripts (SHA-256 Verified)

**Linux & macOS** (installs `tkr` to `~/.local/bin`):

```bash
curl -fsSL https://raw.githubusercontent.com/devxdh/tokrim/main/install.sh | bash
```

**Windows (PowerShell)** (installs `tkr.exe` to `%LOCALAPPDATA%\tokrim\bin`):

```powershell
irm https://raw.githubusercontent.com/devxdh/tokrim/main/install.ps1 | iex
```

<details>
<summary>Build from source</summary>

```bash
git clone https://github.com/devxdh/tokrim.git
cd tokrim
cargo build --release --locked
cp target/release/tkr ~/.local/bin/tkr
```

</details>

---

## Quick Start & Agent Wiring

### 1. Wire It Into Your AI Agent

For **Antigravity** on Windows, this fork recommends **instruction-only mode (no `PreToolUse` hooks)** so it never conflicts with other Antigravity plugins.

```bash
tkr init        # auto-detect installed global agents (instruction-only, no hooks)
tkr doctor      # verify gh/curl/wget and active agent configs
```

Supported global agent configs:

| Agent | Flag | Config Path |
| :--- | :--- | :--- |
| **Antigravity / Gemini CLI** | `--agy` | `~/.gemini/GEMINI.md` |
| **Claude Code** | `--claude` | `~/.claude/CLAUDE.md` |
| **OpenAI Codex CLI** | `--codex` | `~/.codex/AGENTS.md` |
| **OpenCode** | `--opencode` | `~/.config/opencode/AGENTS.md` |
| **Cursor** | `--cursor` | `~/.cursor/rules/tokrim.mdc` |
| **Windsurf** | `--windsurf` | `~/.codeium/windsurf/memories/global_rules.md` |

For project-level tools (**Groq CLI**, **Aider**, **Cline**), run `tkr init --project` to append rules to `./AGENTS.md`.

<details>
<summary>All <code>tkr init</code> flags</summary>

```bash
tkr init --all       # configure all supported global agents
tkr init --dry-run   # preview changes without writing files
tkr init --project   # append rules to ./AGENTS.md
tkr init --hook      # install PreToolUse command rewriting (avoid on Antigravity)
tkr init --code-mode # add Code Mode token-efficiency rules
```

</details>

### 2. Run Commands

```bash
tkr gh pr view 2356 -R asyncapi/generator -c
tkr gh run view 48542850387 -R asyncapi/generator --log
tkr gh api repos/BurntSushi/ripgrep
tkr git diff HEAD~5..HEAD
tkr git log -n 25
tkr curl -sL https://docs.rs/memchr/latest/memchr/
py -3 -m unittest discover -s tests -v 2>&1 | tkr pipe --log
npm test 2>&1 | tkr pipe --log
```

Check cumulative savings anytime:

```bash
tkr stats
```

---

## Windows Guardrails (v1.0.1 Fork Notes)

- **Do not run `tkr init --hook` on Antigravity:** Keep `hook: off` in `tkr doctor` and rely on the two-line instruction snippet in `~/.gemini/GEMINI.md` (saved as UTF-8 without BOM).
- **Do not prefix file redirects with `tkr` on Windows:** In v1.0.1 (`src/runner.rs`), `stdout_is_regular_file()` returns `false` on Windows. Never prefix commands that redirect stdout (`>`, `Out-File`, `Set-Content`) with `tkr` until Windows `GetFileType == FILE_TYPE_DISK` detection is patched.
- **Piping test suites (`| tkr pipe --log`):** When piping failing test commands through `tkr pipe --log`, `tkr pipe` returns exit code `0` after compacting stdin. Always check the preserved test summary line (`FAILED (...)` / `fail N`) or upstream exit code rather than relying only on `$LASTEXITCODE`.
- **Updating this fork:** Do not run `tkr update` (it points to upstream `devxdh/tokrim`). Pull upstream changes into your fork and re-run the cloud build workflow instead:
  ```cmd
  git -C "D:\Documents\Current Documents\Plugins\tokrim" pull upstream main
  git -C "D:\Documents\Current Documents\Plugins\tokrim" push origin main
  ```

---

## Upstream Benchmarks

Measured by upstream on live GitHub, GitLab, Kubernetes, and HTTPS targets (see [REPORT.md](../REPORT.md) and per-tool reports: [gh](../reports/gh.md), [curl/wget](../reports/curl_wget.md), [kubectl](../reports/kubectl.md), [glab](../reports/glab.md)):

| Command | Raw | `tkr` | Saved |
| :--- | ---: | ---: | ---: |
| `gh pr checks 2356 -R asyncapi/generator` | ~584 tok | ~8 tok | **98%** |
| `curl -sL https://en.wikipedia.org/wiki/Rust_(programming_language)` | ~271,203 tok | ~4,486 tok | **98%** |
| `curl -sL https://github.com/asyncapi/generator` | ~95,225 tok | ~5,589 tok | **94%** |
| `curl -sL https://crates.io/api/v1/crates/serde_json` | ~72,390 tok | ~4,942 tok | **93%** |
| `gh run view 48542850387 -R asyncapi/generator --log` | ~58,367 tok | ~8,233 tok | **85%** |
| `gh api repos/asyncapi/generator/pulls/2356` | ~6,275 tok | ~1,593 tok | **74%** |
| `gh api repos/BurntSushi/ripgrep` | ~1,372 tok | ~415 tok | **69%** |
| `curl -sL https://docs.rs/memchr/latest/memchr/` | ~6,611 tok | ~2,306 tok | **65%** |

*(Plain human prose, like a normal issue description, is left untouched so real details stay intact.)*

---

## What It Cleans

| Tool / Command | Pipeline | What `tkr` Does |
| :--- | :--- | :--- |
| `gh pr view/comment`, `gh issue view/comment`, `gh release view`, `gh repo view`, `glab mr/issue/release/repo view` | **Markdown** | Keeps fenced code blocks (` ``` ` / `~~~`) as-is; strips HTML comments, `<svg>`, `<picture>`, base64 images, and badge tables; opens `<details><summary>` blocks. |
| `gh run view --log` / `--log-failed`, `glab ci trace`, `kubectl logs` / `describe`, `docker logs` / `info` | **CI & Pod Logs** | Strips ANSI colors, RFC3339 timestamps, and `##[group]` markers; groups `<job>\t<step>\t` lines under one header per step; collapses duplicate lines into `(xN)`. |
| `gh api`, `gh ... --json`, `glab api`, `kubectl get -o json`, `docker inspect` / `--format json`, HTTP JSON | **JSON** | Drops `null`, empty strings/arrays/objects, and noisy GitHub/GitLab/Kubernetes/Docker boilerplate (`*_url`, `avatar_url`, `_links`, `managedFields`, `GraphDriver`, duplicated PR repos). Keeps `stdout` valid JSON even above 20 KB by structurally trimming oversized arrays. |
| `curl`, `wget -O-` (HTML) | **HTML** | Isolates `<main>`/`<article>` when present; drops `<script>`, `<style>`, `<nav>`, `<footer>`, `<aside>`, `<svg>`; converts headings, lists, links, tables, and `<pre><code class="language-...">` blocks to Markdown. |
| `gh pr diff`, `glab mr diff`, `git diff`, `git show`, `git log -p` | **Diff** | Replaces lockfile (`Cargo.lock`, `package-lock.json`, `yarn.lock`, etc.) and generated/minified (`*.min.js`, `*.snap`, `*.pb.go`, `*.map`) hunks with one-line summaries; keeps source diffs intact (and keeps tiny lockfile-only diffs inline). |
| `git status`, `git log` | **Git** | Strips `(use "git ...")` hints from `git status` without hiding any file; condenses `git log` stanzas into `<sha10> \| <YYYY-MM-DD> \| <author> \| <subject>`. |
| `pytest` | **Pytest** | Strips ANSI, session banners, passing progress/verbose lines, and duplicate warnings into `(xN)`; preserves 100% of `FAILURES`, `ERRORS`, assertion diffs, and captured stdout/stderr for failing tests. |
| `gh`/`glab` lists, `gh pr checks`, `gh search`, `kubectl get`/`events`/`top`, `docker ps`/`images`/`system df` | **List** | Collapses tab or multi-space padding into ` \| `-separated columns, trims `YYYY-MM-DDTHH:MM:SSZ` timestamps to `YYYY-MM-DD`, and summarizes passing `gh pr checks` while keeping failing rows. |
| `<cmd> \| tkr pipe` | **Auto-sniff** | Detects JSON, HTML, diffs, CI logs, or Markdown from `stdin` (or accepts `--json`, `--html`, `--md`, `--log`, `--diff`, `--list`). |

---

## How It Works

1. **Allowlist routing:** `tkr` only cleans known-noisy commands. Everything else (`gh auth`, `gh pr checkout`, `--jq`, `curl -o`, Unix `> file` redirects, and binary files) passes straight through unchanged.
2. **Raw file backup:** When `tkr` trims >= 1 KB from a >= 4 KB payload or caps output over 32 KB, it saves the untouched raw output to a private local file (`0600`) and prints its path:
   ```text
   [tkr: compacted 228.0KB -> 32.1KB (85% saved) | raw: /run/user/1000/tokrim/gh-1796908325-a1b2c3d4.raw]
   ```
   For long CI logs, `tkr` keeps `error`, `FAIL`, and `panic` lines from the middle of the log even when capped. `.raw` files older than 24 hours are deleted automatically.
3. **Streams and exit codes:** `stdin` and `stderr` pass straight through on direct commands, exit codes and signals are preserved, and JSON pipelines always print valid JSON to `stdout` (any spill path goes to `stderr`).

---

## Configuration

| Variable | Default | Purpose |
| :--- | :--- | :--- |
| `TOKRIM_BYPASS` | unset | Set to `1` to skip compaction and pass raw output through. |
| `TOKRIM_MAX_BYTES` | `32768` | Output size cap before spilling + capping triggers. |
| `TOKRIM_SPILL_DIR` | `$XDG_RUNTIME_DIR/tokrim` | Directory for `.raw` recovery files (falls back to `/tmp/tokrim-<uid>` or `%TEMP%\tokrim`). |
| `TOKRIM_STRIP_BOT_FOOTERS` | unset | Set to `1` to strip repetitive bot promo lines (CodeRabbit, Dosu, SonarQube). |

---

## Known Limits

- **JavaScript SPAs:** `curl` only fetches initial server HTML. When a page renders solely in client-side JS (`<div id="root"></div>`), `tkr` falls back to extracting `<title>` and `<meta name="description">`.
- **Bot CAPTCHAs:** If a site returns a bot challenge (like DuckDuckGo HTML), `tkr` prints the challenge notice as-is; use a JSON API instead.
- **Plain-text issues:** Bug reports written in plain prose come back with ~0% cut so details stay intact.

---

## Contributing & License

Contributions are welcome. See [CONTRIBUTING.md](../CONTRIBUTING.md) to get started and [architecture.md](../architecture.md) for how routing, cleaners, and `.raw` spill recovery fit together.

Licensed under [MIT](../LICENSE). Forked from [devxdh/tokrim](https://github.com/devxdh/tokrim).
