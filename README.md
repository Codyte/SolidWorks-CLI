English · [Português (Brasil)](README.pt-BR.md)

# SolidWorks-CLI — AI for SOLIDWORKS from your agent
[![Version](https://img.shields.io/badge/version-v0.34.3-0a6f94)](https://startautomation.com.br/en/solidworks-cli/)
[![Source](https://img.shields.io/badge/source-private-334155)](LICENSE)
[![License](https://img.shields.io/badge/license-proprietary-b91c1c)](LICENSE)
[![Runtime](https://img.shields.io/badge/.NET%20Framework-4.8-512bd4)](https://startautomation.com.br/en/solidworks-cli/)
[![Platform](https://img.shields.io/badge/platform-Windows%20x64-0078d4)](https://startautomation.com.br/en/solidworks-cli/)
[![Verbs](https://img.shields.io/badge/verbs-92-0a7f3f)](docs/VERBS.md)
[![Writes](https://img.shields.io/badge/writes-dry--run%20by%20default-d97706)](SECURITY.md)
[![Install](https://img.shields.io/badge/install-zero%20UAC-0f766e)](#installation)


> **Not an MCP server.** SolidWorks-CLI is a command line: any AI agent that runs terminal commands (Claude Code, Codex, GitHub Copilot, Cursor, Gemini CLI) drives it and reads JSON back. [CLI vs MCP vs vendor AI, compared](https://startautomation.com.br/solidworks-cli/ia-e-mcp/) (in Portuguese).

**AI-assisted SOLIDWORKS automation from the command line — 92 JSON verbs over late-bound COM, dry-run by default, zero UAC, and your CAD models never leave your computer.**

> **Public showcase repository by [Codyte](https://github.com/Codyte) / START Automação Industrial Ltda** (CNPJ `67.756.261/0001-07`).
> SolidWorks-CLI is **100% proprietary commercial software**; source code and binaries are not hosted in this repository.
> *Independent product — not affiliated with, authorized by, or endorsed by Dassault Systèmes SOLIDWORKS Corporation. SolidWorks-CLI drives your own locally licensed SOLIDWORKS installation via its public COM API and ships zero SOLIDWORKS binaries or interop libraries.*

---

## What SolidWorks-CLI does

SolidWorks-CLI turns the local SOLIDWORKS COM API into **92 predictable command-line verbs** with JSON in and JSON out, built specifically to be driven by AI coding agents (Claude Code, Codex, Cursor) or local engineering scripts:

- Inspect feature trees, dimensions, holes, mass properties, mates, interferences, and BOMs as structured JSON.
- Author dimensioned 2D sketches, 3D features (extrude, cut, revolve, fillet, chamfer, shell, mirror, patterns, datums), assemblies, mates, and 3-view engineering drawings.
- Export STEP, STL, Parasolid, PDF, DXF, and DWG deliverables repeatably.
- Validate and transactionally build declarative mechanical CAD specifications from JSON (`solid build --spec`).

## Why it is shaped this way

Automating a live desktop CAD session reliably requires explicit engineering boundaries:

- **ROT, never ProgID:** Every attach goes through the Windows Running Object Table (`solid sessions`, `--pid`), never `CreateObject("SldWorks.Application")`, which can spawn hidden `/embed` sessions with missing add-ins. CLI and SOLIDWORKS always run under the same user and same elevation level.
- **Single-caller Ring-1 mutex:** SOLIDWORKS COM is synchronous and single-threaded. A machine-wide mutex (`Global\SolidWorksCli.Ring1`) refuses overlapping Ring-1 calls cleanly with `ring1-busy` across terminals and subagents, while Ring-0 verbs (`version`, `env`, `sessions`, `spec-check`, `api-sig`, `where`, `kb`, ...) answer even with SOLIDWORKS closed.
- **Late-bound COM, zero Dassault DLLs:** A single Windows x64 `.NET Framework 4.8` binary drives your installed SOLIDWORKS via late binding. Zero `SolidWorks.Interop.*` or Dassault binaries are bundled or redistributed.
- **Persistent geometry references (`GetPersistReference3`):** Faces, edges, and vertices are addressed by persistent references and short `@fN` handles — never fragile selection indices that silently shift to the wrong face after a feature tree edit. Stale handles are caught and refused (`handle-stale`).
- **Dry-run by default + sandbox & path policy:** Every write verb previews its plan without modifying any model until `--apply` is passed. `solid sandbox` copies parts into `workspace/scratch/`, `solid pack-and-go` isolates assemblies with rewritten references, and `workspace/policy.json` enforces `readOnly` and `writable` folders.
- **Declarative JSON CAD specs (`solid build --spec`):** Check parameters, units, expressions, and requirements offline (`spec-check`, `spec-show`, `spec-set`), extract specs from existing models (`spec-extract`), and run transactional builds with automatic backup and journaled rollback.
- **Sealed knowledge base (`solid-kb1`):** Curated technical guides (verified COM quirks, spec design reference, and reusable recipes) ship encrypted to the license and unlock automatically for your AI agent via `solid kb <file>`.

## Quick JSON example

Every verb returns one deterministic JSON envelope (`ok`, `verb`, `dryRun`, `data` or `error`):

```powershell
# 1. Inspect the active session (read-only)
solid info --pick activeDocument

# 2. Preview a fillet on a persistent edge handle (dry-run — writes nothing)
solid fillet --ref '@f12' --radius 1.5mm

# 3. Chain a sandboxed multi-step edit in a single COM attach
solid batch --inline "sandbox --file models/Bracket.SLDPRT; sketch --on top --name S1 --rect 0,0,20,10; cut --sketch S1 --depth 5mm; refs-list --kind edge --limit 1; fillet --ref @f1 --radius 0.5mm" --apply
```

```json
{
  "ok": true,
  "verb": "fillet",
  "dryRun": true,
  "data": {
    "document": "C:\\work\\workspace\\scratch\\Bracket-20260418-101500.SLDPRT",
    "sandbox": true,
    "policy": "writable",
    "radiusMm": 1.5,
    "edges": ["@f12"],
    "wouldDo": "Create constant-radius fillet (1.5 mm) on 1 edge"
  }
}
```

## 9 verb families (92 verbs)

Browse the compact summary in **[docs/VERBS.md](docs/VERBS.md)** or the full searchable web reference at **[startautomation.com.br/solidworks-cli/verbos/](https://startautomation.com.br/solidworks-cli/verbos/)**:

| Family | Verbs | What it covers | Web reference |
|---|---:|---|---|
| **Session & Files** | 13 | ROT attach, open, activate, rebuild, check, save, sandbox, Pack and Go | [session-and-files](https://startautomation.com.br/solidworks-cli/verbos/session-and-files/) |
| **Inspect & Measure** | 15 | Feature tree, dimensions, bounding boxes, distances, mass, holes, configs, equations | [inspect-and-measure](https://startautomation.com.br/solidworks-cli/verbos/inspect-and-measure/) |
| **Sketch Authoring** | 10 | Dimensioned 2D profiles, sketch read, relations, offsets, mirrors, patterns, trims | [sketch-authoring](https://startautomation.com.br/solidworks-cli/verbos/sketch-authoring/) |
| **Part Features** | 17 | Extrude, cut, revolve, fillet, chamfer, shell, mirror, patterns, datums, materials | [part-features](https://startautomation.com.br/solidworks-cli/verbos/part-features/) |
| **Assemblies & Mates** | 10 | Component insert/move, datum & face mates, BOM, interference audit, assembly diff | [assemblies-and-mates](https://startautomation.com.br/solidworks-cli/verbos/assemblies-and-mates/) |
| **Drawings & Export** | 7 | 3-view drawings, section views, hole callouts, STEP / STL / Parasolid / PDF / DXF / DWG | [drawings-and-export](https://startautomation.com.br/solidworks-cli/verbos/drawings-and-export/) |
| **Spec & Build** | 5 | Offline spec validation, parameter edits, model extraction, transactional builds | [spec-and-build](https://startautomation.com.br/solidworks-cli/verbos/spec-and-build/) |
| **Geometry Refs & API** | 7 | Persistent `@fN` face/edge handles, geometry queries, Ring-0 COM reflection & probing | [geometry-refs-and-api](https://startautomation.com.br/solidworks-cli/verbos/geometry-refs-and-api/) |
| **Environment & Safety** | 8 | Install diagnostics, ROT sessions, health checks, path policy lookup, sealed KB, batch | [environment-and-safety](https://startautomation.com.br/solidworks-cli/verbos/environment-and-safety/) |

## Technical Documentation

- **[docs/VERBS.md](docs/VERBS.md)** — Complete catalog of all 92 CLI verbs, options, and JSON schemas.
- **[docs/AGENTS.md](docs/AGENTS.md)** — Agent operating manual: rings, ROT attach, dry-run/sandbox loop, and invariants.
- **[docs/SKILL.md](docs/SKILL.md)** — AI agent skill entry point and command permissions.
- **[docs/INSTALL.md](docs/INSTALL.md)** — Installation, user-space PATH setup, and update guide.
- **[docs/SPEC-DESIGN.md](docs/SPEC-DESIGN.md)** — Declarative JSON CAD specification format for `solid build --spec`.
- **[docs/EULA.md](docs/EULA.md)** — Commercial End-User License Agreement.

## Installation

One-line user-space bootstrap in PowerShell 7 (`pwsh`) — **zero UAC, zero scheduled tasks, zero Python**:

```powershell
irm https://startautomation.com.br/solidworks-cli/install.ps1 | iex
```

It verifies the package SHA-256 hash, installs under `%USERPROFILE%\.agents\skills\solidworks-cli`, adds `solid` to your User `PATH`, creates Claude Code / Codex skill links, and runs `solid init` cleanly without touching system folders. Update later in place with `solid update` (preserving `solid.lic` and `workspace/`).

**Requirements:** Windows 10 or 11 x64 (`.NET Framework 4.8` preinstalled), PowerShell 7 (`pwsh`), and a local licensed SOLIDWORKS installation.

## Trial & Licensing

- **14-day free trial:** Request a free 14-day evaluation license with your corporate email at **[startautomation.com.br/en/solidworks-cli/](https://startautomation.com.br/en/solidworks-cli/)**. Trials verify their start date once using a minimal 4-field payload (`v`, `machineId`, `serial`, `nonce`) and run offline for the rest of the 14-day window.
- **Perpetual license — R$ 850 (launch batch):** One-time payment per machine, **never expires**, activated online once, then **100% offline**. Includes free hardware-replacement reissues under the EULA.

## Security & Legal

- **Security policy & vulnerability reporting:** [SECURITY.md](SECURITY.md)
- **Proprietary license notice:** [LICENSE](LICENSE)
- **Commercial EULA:** [startautomation.com.br/solidworks-cli/eula](https://startautomation.com.br/solidworks-cli/eula)
- **Support & commercial inquiries:** `carlos@startautomation.com.br` — [startautomation.com.br/en/solidworks-cli/](https://startautomation.com.br/en/solidworks-cli/)
