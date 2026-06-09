# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

An AI-powered static analysis skill for embedded firmware projects. It analyzes map files, linker scripts, RTOS configuration, flash layouts, and source code to produce structured optimization recommendations in Chinese. This is a **read-only analysis tool** — it never modifies target project code, only reports findings.

The skill is deployed as a Codex plugin (`.codex-plugin/plugin.json`, version 3.0.0) and invoked via `skills/embedded-memory-analyzer/SKILL.md`.

There are no build, lint, or test commands — this is a skill definition consumed by an AI agent, not an executable program.

**Current supported platforms:** ESP32 (full), STM32 (platform definition ready)

## Core Principles

1. Read-only analysis — recommendations only, never modify code
2. Data-driven — every finding must cite map file, source code, or config data
3. Priority: 🔴 High → 🟡 Medium → 🟢 Low
4. Reports in Chinese, key terms in English
5. **Platform-agnostic** — common engine + platform adapter layer

## Architecture

```
skills/embedded-memory-analyzer/
├── SKILL.md                          ← Entry point: 4-wave/12-phase orchestrator
│
├── common/                           ← Platform-independent analysis engine (10 modules)
│   ├── discovery.md                  ← Project discovery & context collection
│   ├── map-parsing.md                ← GNU ld map parsing (size/nm/objdump)
│   ├── code-structure.md             ← Module design + dead code + compiler opt
│   ├── memory-attributes.md          ← Storage class + struct alignment
│   ├── heap-fragmentation.md         ← Heap fragmentation & dynamic allocation
│   ├── startup-init.md               ← Startup audit + .init_array/.bss/.noinit
│   ├── runtime-safety.md             ← Concurrency safety + watchdog
│   ├── performance.md                ← Cache/TCM + power sleep + hot-spot
│   ├── cpp-features.md               ← C++ exceptions/RTTI/vtable (conditional)
│   └── stack-analysis.md             ← Stack overflow risk (used by P5/P9)
│
├── platforms/                        ← Platform adapter layer
│   ├── _template/
│   │   └── platform.md               ← Template + required files checklist
│   ├── esp32/                        ← ESP32/ESP-IDF (9 files, complete)
│   │   ├── platform.md               ← Identity, memory map, capabilities, attr macros
│   │   ├── discovery.md              ← sdkconfig/CMakeLists project detection
│   │   ├── map-parsing.md            ← .iram0/.rtc/.ext_ram section names
│   │   ├── linker-review.md          ← PSRAM DMA check, IRAM/DRAM thresholds
│   │   ├── freertos-config.md        ← Kconfig FreeRTOS (CONFIG_FREERTOS_*)
│   │   ├── storage-layout.md         ← partitions.csv + NVS wear
│   │   ├── power-sleep.md            ← Deep sleep, RTC memory, tickless
│   │   ├── cache-dma.md              ← Flash cache, IRAM_ATTR, PSRAM DMA
│   │   ├── kconfig-features.md       ← Kconfig → memory mapping
│   │   └── watchdog.md               ← TWDT/IWDT, panic handling
│   └── stm32/                        ← STM32 (2 files, platform definition)
│       ├── platform.md               ← Cortex-M families, CCM/TCM/ITCM
│       └── discovery.md              ← CubeIDE/Keil/PlatformIO detection
│
├── references/                       ← Supplementary reading (loaded as context)
│   └── platforms/esp32/              ← Cleaned ESP32 reference docs
│       ├── esp32-memory-layout.md
│       ├── esp32-storage-class.md
│       ├── freertos-api-compliance.md
│       ├── freertos-config-guide.md
│       └── idf-map-format.md
│
├── prompts/                          ← Mode-specific templates
│   ├── quick-check.md                ← 5-min health scan
│   ├── deep-dive.md                  ← Full 12-phase analysis
│   ├── diff-review.md                ← Incremental diff between builds
│   ├── component-breakdown.md        ← Component-level memory attribution
│   └── fix-verify.md                 ← Verify previous recommendations
│
.codex-plugin/
  plugin.json                         ← Plugin manifest (v3.0.0)
.gitignore
```

## The 4-Wave / 12-Phase Workflow

```
Wave 0: SETUP (sequential)
  P0 → P1

Wave 1: FOUNDATION (all parallel, no deps)
  P2 (Map + Components)  │  P3 (Linker)  │  P4 (Code Arch)  │  P5 (RTOS)  │  P6 (Storage)

Wave 2: DEEP ANALYSIS (depends on Wave 1, internal parallel)
  P7 (Memory Attributes)  │  P8 (Heap)  │  P9 (Startup)

Wave 3: CROSS-CUTTING (depends on Wave 1+2, internal parallel)
  P10 (Runtime Safety)  │  P11 (Performance)  │  P12 (C++, conditional)
```

### Phase → Source Mapping

| Phase | Name | Common Module | Platform Module |
|-------|------|--------------|-----------------|
| P0 | Platform Detection | SKILL.md §0 | platform.md capabilities |
| P1 | Project Discovery | common/discovery.md | platforms/<name>/discovery.md |
| P2 | Map File & Components | common/map-parsing.md | platforms/<name>/map-parsing.md |
| P3 | Linker Script Review | — | platforms/<name>/linker-review.md |
| P4 | Code Architecture & Dead Code | common/code-structure.md | — (platform-agnostic) |
| P5 | RTOS Configuration | — | platforms/<name>/freertos-config.md |
| P6 | Storage Layout & Flash Wear | — | platforms/<name>/storage-layout.md |
| P7 | Memory Attributes | common/memory-attributes.md | platforms/<name>/platform.md attr section |
| P8 | Heap Fragmentation | common/heap-fragmentation.md | minimal (PSRAM heap split) |
| P9 | Startup & Init Audit | common/startup-init.md | minimal (platform init phases) |
| P10 | Runtime Safety & Stability | common/runtime-safety.md | platforms/<name>/watchdog.md |
| P11 | Performance, Cache & Power | common/performance.md | cache-dma.md + power-sleep.md |
| P12 | C++ Feature Audit | common/cpp-features.md | — (platform-agnostic, conditional) |

### Merge Map (v2 → v3)

| Old Phases (v2, 19 phases) | Action | New Phase (v3, 12 phases) |
|----------------------------|--------|---------------------------|
| 0, 1 | Keep | P0, P1 |
| 2 + 12 (component attr) | Merge | P2 |
| 4 | Keep | P3 |
| 5 + 8 | Merge | P4 |
| 6 | Keep | P5 |
| 10 + 18 | Merge | P6 |
| 3 + 13 | Merge | P7 |
| 15 | Keep (reordered) | P8 |
| 7 + 11 (static objects) | Merge | P9 |
| 9 + 16 | Merge | P10 |
| 14 + 17 + 8 (LTO perf) | Merge | P11 |
| 11 (exceptions/RTTI) | Keep (conditional) | P12 |

## Quick-Check Mode

Token-constrained path (5-8 rounds):
```
P0 → P1 → P2(summary+Top-N) → P3(overflow) → P5(3 key configs) → P6(OTA+partition)
→ P7(ISR volatile) → P8(heap ratio) → P10(ISR API + shared data)
```

## Adding a New Platform

1. Copy `platforms/_template/platform.md` to `platforms/<name>/platform.md`
2. Fill in: identity, memory regions, section mapping, attribute macros, capabilities, toolchain prefix
3. Specify `inherits_from` if applicable (e.g., GD32 → STM32)
4. Create platform-specific files for phases where this platform differs
5. Add detection logic to SKILL.md P0 table
6. Add reference docs to `references/platforms/<name>/`

## Data Persistence

- Path: `.claude/embedded-memory-analyzer/last-summary.json` (fallback: `.codex-plugin/`)
- Format: `{"flash_total": int, "ram_total": int, "sections": {...}, "top_symbols": {...}, "timestamp": str, "platform": str, "platform_variant": str}`
- Used by P2 diff comparison and diff-review/fix-verify modes

## Toolchain Notes

- Toolchain prefix is platform-defined (see each platform's `platform.md`)
- Map files 1–5 MB → use `awk`/`sed` stream processing, never read full file into context
- All Bash commands read-only: `nm`, `objdump`, `size`, `readelf`, `grep`, `sort`, `head`, `wc`, `awk`, `sed`
- On Windows: WSL or ESP-IDF CMD; PowerShell cmdlets as fallback
- Missing tool/file → note in report and skip or use defaults
