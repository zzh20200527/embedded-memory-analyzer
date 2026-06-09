# Repository Guidelines

This document is a contributor guide for the **Embedded Memory Analyzer** repository — an AI-powered static analysis skill for embedded firmware, deployed as a [Codex](https://codex.bu.co) plugin (v3.0.0). It is a **read-only knowledge base** consumed by an AI agent during analysis sessions; there is no executable code to build or run.

## Project Structure & Module Organization

```
skills/embedded-memory-analyzer/
├── SKILL.md                          # Entry point: 4-wave / 12-phase orchestrator
├── common/                           # Platform-independent analysis engine (10 modules)
│   ├── discovery.md                  # Project discovery & context collection
│   ├── map-parsing.md                # GNU ld map parsing (size / nm / objdump)
│   ├── code-structure.md             # Module design, dead code, compiler opt
│   ├── memory-attributes.md          # Storage class, struct alignment
│   ├── heap-fragmentation.md         # Heap fragmentation & dynamic allocation
│   ├── startup-init.md               # Startup audit, .init_array / .bss / .noinit
│   ├── runtime-safety.md             # Concurrency safety, watchdog
│   ├── performance.md                # Cache / TCM / power sleep
│   ├── cpp-features.md               # C++ exceptions, RTTI, vtable (conditional)
│   └── stack-analysis.md             # Stack overflow risk
├── platforms/                        # Platform adapter layer
│   ├── _template/                    # Template for new platforms
│   ├── esp32/                        # ESP32 / ESP-IDF (9 module files, complete)
│   └── stm32/                        # STM32 (platform definition ready)
├── references/                       # Supplementary reference documents
│   └── platforms/esp32/              # Cleaned ESP32 reference docs
└── prompts/                          # Mode-specific analysis templates
    ├── quick-check.md                # 5-min health scan
    ├── deep-dive.md                  # Full 12-phase analysis
    ├── diff-review.md                # Incremental diff between builds
    ├── component-breakdown.md        # Component-level memory attribution
    └── fix-verify.md                 # Verify previous recommendations

.codex-plugin/
    plugin.json                       # Plugin manifest (name, version, tags, entry)
```

All analysis logic lives in `.md` files organized by scope: **common** holds reusable, platform-agnostic modules; **platforms** contains adapter modules with platform-specific details; **prompts** defines entry-templates for each analysis mode; **references** provides supplementary reading loaded as context.

**Supported platforms:** ESP32 (full), STM32 (platform definition ready).

## Analysis Workflow

The skill follows a 4-wave / 12-phase execution model orchestrated by `SKILL.md`:

```
Wave 0: SETUP — P0 (Platform Detection) → P1 (Project Discovery), sequential
Wave 1: FOUNDATION — P2–P6, all parallel (no dependencies)
Wave 2: DEEP ANALYSIS — P7–P9, depends on Wave 1
Wave 3: CROSS-CUTTING — P10–P12, depends on Wave 1+2, C++ conditional
```

## Coding Style & Naming Conventions

- All analysis modules are plain Markdown files — no source code to lint.
- File names use **kebab-case** (e.g., `heap-fragmentation.md`, `freertos-config.md`).
- Reports are written in **Chinese** with **English key terms** preserved (e.g., `IRAM_ATTR`, `CONFIG_FREERTOS_*`).
- Priority labels: 🔴 High → 🟡 Medium → 🟢 Low (defined core principle).
- Every finding must cite a source (map file, source code, config data).
- Platform adapter files use named sections: `Identity`, `Memory Regions`, `Section Mapping`, `Attribute Macros`, `Capabilities`, `Toolchain Prefix`.

## Commit & Pull Request Guidelines

- Commit messages follow **conventional style**: concise subject line, capitalised, imperative mood (e.g., `Initial commit`, `Merge branch 'main'`).
- PR descriptions should summarise the analysis change, link the related issue if any, and note which platform modules were added or modified.
- For new platform support, include a checklist of required module files as defined in `platforms/_template/platform.md`.

## Adding a New Platform

1. Copy `platforms/_template/platform.md` to `platforms/<name>/platform.md`.
2. Fill in identity, memory regions, section mapping, attribute macros, capabilities, and toolchain prefix.
3. Set `inherits_from` if the platform shares a base (e.g., GD32 → STM32).
4. Create platform-specific files for phases where behaviour differs from the common engine.
5. Add detection logic to `SKILL.md` P0 table.
6. Add reference docs to `references/platforms/<name>/`.

## Security & Configuration Tips

- The tool is **read-only** — it never modifies target project code. All findings are recommendations only.
- Data persistence is limited to `.claude/embedded-memory-analyzer/last-summary.json` (fallback `.codex-plugin/`) for diff comparisons.
- Map files larger than 1 MB must be processed via streaming (`awk` / `sed`) — never read the full file into context.
- All analysis commands are **read-only**: `nm`, `objdump`, `size`, `readelf`, `grep`, `sort`, `head`, `wc`, `awk`, `sed`.
- Missing tools or files should be noted in the report and skipped gracefully using defaults.
