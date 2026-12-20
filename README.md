<div align="center">

# tokrim (`tkr`) - Windows & Antigravity Fork

**Cut terminal noise before your AI assistant reads it, so your daily quota lasts longer.**

A lightweight, MIT-licensed fork of [devxdh/tokrim](https://github.com/devxdh/tokrim) with 1-click Windows cloud builds and safe, no-hook wiring for Antigravity and Claude Code.

[![License: MIT](https://img.shields.io/badge/LICENSE-MIT-64748b?style=for-the-badge)](LICENSE)
[![Platform: Windows | macOS | Linux](https://img.shields.io/badge/PLATFORM-WINDOWS%20%7C%20MACOS%20%7C%20LINUX-2563eb?style=for-the-badge)](docs/TECHNICAL_GUIDE.md#install)

**[What It Does](#what-it-does)** | **[Real Project Stats](#real-project-stats)** | **[Why I Use It](#why-i-use-it-in-my-projects)** | **[Optional Brightspace Study Sync Add-On](#optional-add-on-for-brightspace-study-sync)** | **[Technical User Guide](docs/TECHNICAL_GUIDE.md)**

</div>

---

## What It Does

Whenever an AI coding assistant checks your project (running tests, viewing recent code changes, or reading GitHub logs), the terminal dumps thousands of repetitive lines back into the chat. Most of that output is filler: timestamps, passing-test banners, lockfile walls, and formatting padding. Your AI still has to spend tokens to read all of it.

**`tokrim` (`tkr`)** sits quietly in front of those commands on your computer. It trims the repetitive junk locally before the AI sees it, while keeping every real error, pass/fail count, and code change intact. Whenever it trims a large output, it also saves the untouched full log to a temporary file on your PC so nothing is ever lost.

| Without `tokrim` | With `tokrim` (`tkr`) |
| :--- | :--- |
| Long test suites, git diffs, and GitHub logs flood the AI's context window | Repetitive noise is stripped locally on your PC before it reaches the AI |
| Free-tier and daily AI limits burn down fast during debugging | Smaller outputs mean noticeably more work per session |
| Short outputs still risk breaking if a wrapper gets aggressive | Small, clean outputs pass straight through untouched |
| Missing details force you to re-run commands | Every trimmed output includes a local path to the full untouched raw log |

---

## Real Project Stats

Instead of relying only on synthetic benchmarks, I tested `tkr` (`v1.0.1`, read-only on Windows 11) directly on the daily commands I run across **[Brightspace Study Sync](https://github.com/Pyranpu/brightspace-study-sync)** and **FrogBot0**:

| Daily Project Task | Without `tkr` | With `tkr` | Output Saved | Signal Kept? |
| :--- | :--- | :--- | :--- | :--- |
| **Brightspace Study Sync:** Recent code changes (`git diff HEAD~5..HEAD`) | 1,530 KB (~383k tok) | 11.1 KB (~2.8k tok) | **99.3%** | Yes (headers, hunks, raw backup) |
| **Brightspace Study Sync:** Full 143-test Python suite (`unittest`) | 38.7 KB (~9.7k tok) | 11.7 KB (~2.9k tok) | **69.8%** | Yes (all pass/fail totals & errors kept) |
| **Brightspace Study Sync:** Last 25 commits (`git log -n 25`) | 5.4 KB (~1.3k tok) | 2.9 KB (~0.7k tok) | **45.6%** | Yes (all 25 commits kept) |
| **FrogBot0:** Recent code changes (`git diff HEAD~5..HEAD`) | 47.2 KB (~11.8k tok) | 11.2 KB (~2.8k tok) | **76.3%** | Yes (headers, hunks, raw backup) |
| **FrogBot0:** Last 20 commits (`git log -n 20`) | 4.7 KB (~1.2k tok) | 2.5 KB (~0.6k tok) | **47.3%** | Yes (all 20 commits kept) |
| **FrogBot0:** Small 29-test suite (`npm test`) | 4.9 KB (~1.2k tok) | 4.9 KB (~1.2k tok) | **0.0%** | Safe passthrough (all 56 lines kept) |
| **Total Across All 6 Daily Tasks** | **1,631 KB (~408k tok)** | **44.3 KB (~11.1k tok)** | **97.3%** | **Zero lost errors or totals** |

*Even if you exclude the large 1.53 MB Brightspace code diff, `tokrim` still cut the remaining 5 everyday commands by **67.1%** (100.9 KB down to 33.2 KB) with no slowdown (21.9 s raw vs. 17.2 s with `tkr`). On small test runs like FrogBot0's 29-test suite, it leaves the output completely untouched.*

---

## Why I Use It in My Projects

- **Protects AI quotas during real work:** In projects like **[Brightspace Study Sync](https://github.com/Pyranpu/brightspace-study-sync)** (143+ unit tests, multi-OS GitHub Actions logs, and frequent UI/script diffs), one noisy terminal dump can eat a huge chunk of an AI session. Trimming noise locally stretches free and paid limits without sacrificing accuracy.
- **Zero local Rust setup on Windows:** This fork adds a 1-click GitHub Actions workflow that builds a clean Windows `tkr.exe` in the cloud (with SHA-256 verification), so you do not need to install Rust or C++ build tools on your laptop.
- **No fragile hooks:** Instead of hooking into every tool call (which can break or conflict with other Antigravity plugins), this setup uses a simple two-line instruction rule so `tkr` stays lightweight and predictable.

---

## Optional Add-On for Brightspace Study Sync

Using **[Brightspace Study Sync](https://github.com/Pyranpu/brightspace-study-sync)**? You do **not** need `tokrim` to organize Brightspace courses, build exam cheat sheets, or sync NotebookLM.

If you also use Antigravity or Claude Code heavily for coding, custom scripts, or plugin development alongside Brightspace Study Sync, you can add `tokrim` as an **optional, no-hook companion tool**:
- Inside Brightspace Study Sync, run `/setupfull plugins` to view and toggle optional companion tools (an opt-in `tokrim` toggle is tracked in our roadmap for 1-click setup).
- Or install it directly right now using the step-by-step instructions in the **[Technical User Guide](docs/TECHNICAL_GUIDE.md#install)**.

---

## Guides & Links

- **[Technical User Guide](docs/TECHNICAL_GUIDE.md):** Full installation steps (1-click Windows cloud build, Homebrew, Cargo, install scripts), agent wiring flags, complete list of what `tkr` cleans, environment variables, and Windows guardrails.
- **[Brightspace Study Sync](https://github.com/Pyranpu/brightspace-study-sync):** Companion open-source study and research workspace plugin for Google Antigravity and Claude Code.
- **[Upstream Benchmarks (REPORT.md)](REPORT.md):** Upstream test results across GitHub, GitLab, Kubernetes, Docker, and `curl`/`wget`.
- **[Architecture & Internals](architecture.md):** How routing, cleaners, and `.raw` backup recovery work under the hood.
- **[Upstream Repository (`devxdh/tokrim`)](https://github.com/devxdh/tokrim):** Original MIT-licensed project by `devxdh`.
