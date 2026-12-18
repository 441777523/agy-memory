<div align="center">

<img src="./assets/logo.svg" width="76" height="76" alt="agy-memory Logo" />

# agy-memory

**Lightweight cross-session persistent memory plugin for Antigravity — minimal pointer rule + append-only `MEMORY.md` fact store + archive search & cross-agent handoff**

*Zero dependencies · Tiny constant prompt footprint · Interoperates with Gemini Local Master Hub shared memory*

<p>
  <a href="https://wool.softsky.site/?sort=new"><img src="https://img.shields.io/badge/SoftSky%20Free%20AI%20Radar-19200%2B%20Free%20APIs%20%26%20Cloud-ff6b00?style=flat-square&logo=cloudflare&logoColor=white" alt="SoftSky Global Free AI & Cloud Resource Radar" /></a>
  <a href="https://www.npmjs.com/package/agy-memory"><img src="https://img.shields.io/npm/v/agy-memory?style=flat-square&logo=npm&label=npm&color=007ec6" alt="npm" /></a>
  <a href="https://github.com/441777523/agy-memory/releases"><img src="https://img.shields.io/github/v/release/441777523/agy-memory?style=flat-square&color=8b5cf6" alt="Release" /></a>
  <a href="./LICENSE"><img src="https://img.shields.io/github/license/441777523/agy-memory?style=flat-square&color=16a34a" alt="License" /></a>
</p>

<p>
  <a href="./README.md">中文文档</a> · <strong>English</strong> · <a href="./CHANGELOG.md">Changelog</a>
</p>

</div>

---

> [!TIP]
> ### 🔥 Featured Companion Site · Global Free AI & Cloud Resource Radar: [**https://wool.softsky.site/?sort=new**](https://wool.softsky.site/?sort=new)
> Live-curated directory of **19,200+** verified free LLM APIs, no-card credits, free image/video generators, forever-free VPS/GPUs, residential IPs & domains — auto-updated every 10 minutes!

## Architecture

Instead of stuffing thousands of lines of history into every prompt, **`agy-memory`** uses a 3-tier pointer architecture:

1. **Pointer Rule (`rules/AGENTS.md`)**: Ultra-compact rule telling Antigravity when to read, append, and archive memory.
2. **Hot Fact Store (`memory/MEMORY.md`)**: Loaded on demand once per session, append-only (`<= 100 lines / 8 KB`).
3. **Cold Archive (`memory/MEMORY.archive.md`)**: Older chronological logs moved here and searched by keyword only.
4. **Cross-Agent Sidecars (Optional)**: Seamlessly reads `MEMORY.gemini.md` and `MEMORY.handoff.md` written by **[gemini-local-master-hub](https://github.com/441777523/gemini-local-master-hub)**.

---

## Installation

```bash
git clone https://github.com/441777523/agy-memory.git
agy plugin install ./agy-memory
cp ~/.gemini/config/plugins/agy-memory/memory/MEMORY.example.md ~/.gemini/config/plugins/agy-memory/memory/MEMORY.md
```

---

## Companion Ecosystem

- **[gemini-local-master-hub](https://github.com/441777523/gemini-local-master-hub)** — Local MCP & OpenAPI hub (53 tools)
- **[agy-ask-gemini](https://github.com/441777523/agy-ask-gemini)** — Offload heavy high-token Antigravity tasks to local Gemini Desktop
- **[agy-quota-guard](https://github.com/441777523/agy-quota-guard)** — Zero-cost PreInvocation quota protection hook

License: [MIT](./LICENSE)
