<div align="center">

<img src="https://raw.githubusercontent.com/nullapt/.github/main/profile/banner.svg" alt="nullapt banner" width="100%"/>

<br/>

**The Private-First Package Manager for AI Skills**

*Cryptographically signed · WASM sandboxed · Offline first*

<br/>

[![Registry](https://img.shields.io/badge/registry-nullapt.dev-4ade80?style=flat-square&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI+PHBhdGggZmlsbD0iIzRhZGU4MCIgZD0iTTEyIDJMMiA3bDEwIDUgMTAtNS0xMC01ek0yIDE3bDEwIDUgMTAtNS0xMC01LTEwIDV6TTIgMTJsMTAgNSAxMC01LTEwLTUtMTAgNXoiLz48L3N2Zz4=)](https://nullapt.dev)
[![Go](https://img.shields.io/badge/go-1.23+-00ADD8?style=flat-square&logo=go&logoColor=white)](https://go.dev)
[![License](https://img.shields.io/badge/license-MIT-4ade80?style=flat-square)](https://github.com/nullapt/nullapt/blob/main/LICENSE)
[![CI](https://img.shields.io/github/actions/workflow/status/nullapt/nullapt/ci.yml?style=flat-square&label=CI&color=4ade80)](https://github.com/nullapt/nullapt/actions)

</div>

---

## What is nullapt?

**nullapt** is an open-source package manager for **AI skills** — WASM-compiled tools that give local LLMs new capabilities via the [Model Context Protocol](https://modelcontextprotocol.io). Every skill is cryptographically signed by its author and runs in a hard capability sandbox, so you know exactly what it can and cannot do before it executes.

```bash
nullapt get web-search        # install a skill
nullapt list                  # see what's installed
nullapt verify ./SKILL.json   # check a signature before trusting
```

Skills live at `~/.nullapt/skills/` and are immediately discoverable by any MCP-compatible client — LM Studio, AnythingLLM, Ollama toolchains — without a restart.

---

## Repositories

| Repo | Description |
|---|---|
| [nullapt/nullapt](https://github.com/nullapt/nullapt) | CLI, registry API, and web marketplace |
| [nullapt/sdk](https://github.com/nullapt/sdk) | Skill-author SDK — helpers for Rust, Go, and TypeScript WASM builds |
| [nullapt/skills](https://github.com/nullapt/skills) | Official curated skill index — browse and submit community skills |
| [nullapt/examples](https://github.com/nullapt/examples) | Minimal skill examples across languages (Rust, TinyGo, AssemblyScript) |
| [nullapt/nullapt-action](https://github.com/nullapt/nullapt-action) | GitHub Action — sign and publish a skill on every tag push |
| [nullapt/vscode-nullapt](https://github.com/nullapt/vscode-nullapt) | VS Code extension — browse, install, and manage skills from the editor |
| [nullapt/homebrew-tap](https://github.com/nullapt/homebrew-tap) | Homebrew tap: `brew install nullapt/tap/nullapt` |

---

## Security model

| Layer | Guarantee |
|---|---|
| **Manifest** (`SKILL.json`) | Declares exact permissions — domains, paths, env vars — nothing else is accessible |
| **Ed25519 signature** | Proves the binary matches what the author signed and published |
| **WASM-WASI sandbox** | Enforces capability limits at the syscall boundary — policy cannot be bypassed |
| **Transparency log** | Every publish is appended; key history is permanently auditable |

A skill without `network.allowed: true` **cannot make HTTP requests** — not by convention, but because the WASM host will kill the syscall.

---

## Get started

```bash
# macOS / Linux
curl -fsSL https://nullapt.dev/install.sh | sh

# Homebrew
brew install nullapt/tap/nullapt

# Go
go install github.com/nullapt/nullapt/cmd/nullapt@latest
```

See the [full documentation](https://github.com/nullapt/nullapt#readme) and [CONTRIBUTING.md](https://github.com/nullapt/nullapt/blob/main/CONTRIBUTING.md) to get involved.

---

<div align="center">
<sub>Built in the open · MIT licensed · security@nullapt.dev</sub>
</div>
