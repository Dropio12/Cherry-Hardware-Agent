# cherryhardware

[![CI](https://github.com/dropio12/cherryhardware/actions/workflows/ci.yml/badge.svg)](https://github.com/dropio12/cherryhardware/actions/workflows/ci.yml)
[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![Mentioned in Awesome KiCad](https://awesome.re/mentioned-badge.svg)](https://github.com/joanbono/awesome-kicad)

AI-powered design review for KiCad. Analyzes schematics, PCB layouts, and Gerbers — catches real bugs before you order boards.

Works with **[Claude Code](https://docs.anthropic.com/en/docs/claude-code)**, **[OpenAI Codex](https://github.com/openai/codex)**, **[GitHub Copilot CLI](https://docs.github.com/en/copilot)**, and **[Gemini CLI](https://github.com/google-gemini/gemini-cli)**, as a **GitHub Action** for automated PR reviews, or as standalone Python scripts you can run anywhere.

---

## Table of Contents

- [What It Does](#what-it-does)
- [Skills](#skills)
- [Quick Start](#quick-start)
- [Installation](#installation)
- [GitHub Action](#github-action)
- [Optional Configuration](#optional-configuration)
- [KiCad Version Support](#kicad-version-support)
- [Project Structure](#project-structure)
- [Contributing](#contributing)
- [Testing](#testing)
- [License](#license)

---

## What It Does

Point your AI agent at a KiCad project and cherryhardware does the rest — parses every schematic and PCB file, traces every net, computes every voltage, and tells you what is wrong before you spend money on boards.

```
> "Analyze my KiCad project at hardware/rev2/"
```

The agent builds a full power tree from feedback dividers, identifies subcircuits (motor drivers, filters, sensors, protection, buses), audits ESD coverage across every connector, validates passive networks mathematically, checks production readiness (BOM lock, decoupling, connector ground distribution), and suggests applicable certifications.

For full worked examples, see:
- [Example 1: Robot controller](example-report-1.md) — schematic + PCB + EMC + SPICE, 184 components
- [Example 2: GNSS disciplined oscillator](example-report-2.md) — 296 components, 10 power rails, Ethernet + USB + SMA

For the parsing and analysis methodology, see [How It Works](how-it-works.md).

### Analysis coverage

| Domain | What it checks |
|---|---|
| **Power** | Regulator Vout from feedback dividers (~65 Vref families), power sequencing, enable chains, inrush, sleep current |
| **Analog** | Opamp gain/bandwidth (per-part behavioral models), voltage dividers, RC/LC filters, crystal load caps |
| **Protection** | TVS/ESD mapping, reverse polarity FETs, fuse sizing, clamping voltage |
| **Digital** | I2C pull-up validation with rise time calculation, SPI CS counts, UART voltage domains, CAN termination |
| **Domain** | RF chains, Ethernet, HDMI, memory, BMS, motor drivers, sensors, display/touch, audio, LED drivers, debug interfaces, and more (40 detectors total) |
| **Derating** | Capacitor voltage (ceramic 50%/electrolytic 80%), IC abs max, resistor power. Commercial/military/automotive profiles. |
| **PCB** | Thermal via adequacy, zone stitching, trace width vs current, DFM scoring, impedance, proximity/crosstalk |
| **Manufacturing** | MPN coverage audit, JLCPCB/PCBWay format export, assembly complexity scoring |
| **Lifecycle** | Component EOL/NRND/obsolescence alerts, temperature grade audit, alternative part suggestions |
| **Thermal** | Junction temperature estimation for LDOs, switching regulators, shunt resistors. Package Rθ_JA lookup, thermal via correction. |
| **EMC** | Ground plane voids, decoupling, I/O filtering, switching harmonics, clock routing, diff pair skew, board edge radiation, PDN impedance, ESD paths, crosstalk. FCC/CISPR/automotive/military. |

---

## Skills

| Skill | Description |
|---|---|
| **kicad** | Parse and analyze KiCad schematics, PCB layouts, Gerbers, and PDF reference designs. Automated subcircuit detection, design review, DFM. |
| **spice** | SPICE simulation — generates testbenches for detected subcircuits, validates filter frequencies, opamp gains, divider ratios. Monte Carlo tolerance analysis. Supports ngspice, LTspice, Xyce. |
| **emc** | EMC pre-compliance — 44 rule checks for radiated emission risks, PDN impedance, diff pair skew, ESD paths. FCC/CISPR/automotive/military. |
| **datasheets** | Extract structured specs from datasheet PDFs — pinouts, electrical characteristics, peripherals, topology. Per-MPN caching with quality scoring. |
| **kidoc** | *(beta)* Engineering documentation — HDD, CE technical file, ICD, design review, manufacturing, and more. Auto-generated figures, PDF/DOCX/ODT/HTML output. |
| **bom** | Full BOM lifecycle — analyze, source, price, export tracking CSVs, generate per-supplier order files. |
| **digikey** | Search DigiKey for components and download datasheets via API. |
| **mouser** | Search Mouser for components and download datasheets. |
| **lcsc** | Search LCSC for components (production sourcing, JLCPCB parts library). |
| **element14** | Search Newark/Farnell/element14 (one API, three storefronts). |
| **jlcpcb** | JLCPCB fabrication and assembly — design rules, BOM/CPL format, ordering workflow. |
| **pcbway** | PCBWay fabrication and assembly — turnkey with MPN-based sourcing. |

---

## Quick Start

```
# Claude Code
/plugin marketplace add dropio12/cherryhardware
/plugin install cherryhardware@cherryhardware

# Then point the agent at your project
> "Analyze my KiCad project at hardware/rev2/"
> "Will my board pass FCC Class B?"
> "Source all the parts for my board, I'm building 5 prototypes"
```

The analysis scripts are **pure Python 3.10+** with zero required dependencies. No pip install, no Docker, no KiCad installation needed.

---

## Installation

### Claude Code

```
/plugin marketplace add dropio12/cherryhardware
/plugin install cherryhardware@cherryhardware
```

> **Note:** `/plugin update` may not detect new versions due to a [known Claude Code issue](https://github.com/anthropics/claude-code/issues/36317).
> To get the latest version, clear the cache and reinstall:
> ```
> rm -rf ~/.claude/plugins/cache/cherryhardware ~/.claude/plugins/marketplaces/cherryhardware
> /plugin marketplace add dropio12/cherryhardware
> /plugin install cherryhardware@cherryhardware
> ```

### OpenAI Codex

Use Codex's built-in skill installer:

```
"Use $skill-installer to install the cherryhardware skills from https://github.com/dropio12/cherryhardware"
```

Or install manually into `~/.codex/skills/`.

### Google Gemini CLI

```bash
# Clone and link all 12 skills at once
git clone https://github.com/dropio12/cherryhardware.git
gemini skills link ./cherryhardware/skills

# Or install individually (requires Gemini CLI >= Jan 13 2026)
for skill in kicad spice emc datasheets bom digikey mouser lcsc element14 jlcpcb pcbway kidoc; do
  gemini skills install https://github.com/dropio12/cherryhardware.git --path skills/$skill
done
```

<details>
<summary>Manual install (all platforms)</summary>

**Claude Code (macOS / Linux):**

```bash
git clone https://github.com/dropio12/cherryhardware.git
cd cherryhardware
mkdir -p ~/.claude/skills
for skill in kicad spice emc datasheets bom digikey mouser lcsc element14 jlcpcb pcbway kidoc; do
  ln -sf "$(pwd)/skills/$skill" ~/.claude/skills/$skill
done
```

**OpenAI Codex (macOS / Linux):**

```bash
git clone https://github.com/dropio12/cherryhardware.git
cd cherryhardware
mkdir -p ~/.codex/skills
for skill in kicad spice emc datasheets bom digikey mouser lcsc element14 jlcpcb pcbway kidoc; do
  ln -sf "$(pwd)/skills/$skill" ~/.codex/skills/$skill
done
```

**Windows PowerShell (Codex):**

```powershell
git clone https://github.com/dropio12/cherryhardware.git
cd cherryhardware
New-Item -ItemType Directory -Force "$HOME\.codex\skills" | Out-Null
"kicad","spice","emc","datasheets","bom","digikey","mouser","lcsc","element14","jlcpcb","pcbway","kidoc" | ForEach-Object {
  New-Item -ItemType SymbolicLink -Path "$HOME\.codex\skills\$_" -Target "$(Get-Location)\skills\$_" -Force | Out-Null
}
```

Note: Windows symlinks may require Developer Mode or elevated privileges.

</details>

For detailed installation, upgrade, and platform-specific troubleshooting, see [install-guidance.md](install-guidance.md).

---

## GitHub Action

Every push and PR that touches KiCad files gets a commit status check and a structured review comment — power tree, SPICE results, EMC risk, thermal analysis, and more.

```yaml
- uses: dropio12/cherryhardware@v1
  with:
    severity: warning
    spice: true
    diff-base: true   # compare against base branch on PRs
```

See [github-action.md](github-action.md) for workflow examples, diff-based PR reviews, and AI-powered review configuration.

---

## Optional Configuration

### SPICE simulator

Required for the `spice` skill. Auto-detected — install any one:

```bash
apt install ngspice   # or download LTspice / Xyce
```

### Distributor API keys

Falls back to web search without these. Required for higher-reliability datasheet downloading and component sourcing.

| Service | Environment variable | Where to get it |
|---|---|---|
| DigiKey | `DIGIKEY_CLIENT_ID`, `DIGIKEY_CLIENT_SECRET` | [developer.digikey.com](https://developer.digikey.com/) |
| Mouser | `MOUSER_SEARCH_API_KEY` | My Mouser → APIs |
| element14 | `ELEMENT14_API_KEY` | [partner.element14.com](https://partner.element14.com/) |
| LCSC | *(none)* | Free community API |

### Optional Python packages

```bash
pip install requests    # better HTTP for datasheet downloads
pip install playwright  # JS-heavy datasheet sites
pip install pdftotext   # PDF text extraction
```

These are never imported by the core analysis path — they are only used in datasheet downloading and web scraping fallbacks.

---

## KiCad Version Support

| Version | Schematic | PCB | Gerber |
|---|---|---|---|
| KiCad 10 | Full | Full | Full |
| KiCad 9 | Full | Full | Full |
| KiCad 8 | Full | Full | Full |
| KiCad 7 | Full | Full | Full |
| KiCad 6 | Full | Full | Full |
| KiCad 5 | Full (legacy `.sch` + `.lib`) | Full | Full |

---

## Project Structure

```
skills/
├── kicad/            # Core analysis skill (schematic, PCB, Gerber, thermal, diff, what-if)
│   ├── SKILL.md      # Skill definition — triggers and usage docs for AI agents
│   ├── scripts/      # Python analysis scripts (zero-dependency, Python 3.10+)
│   └── references/   # Methodology guides (19 files)
├── datasheets/       # Structured extraction pipeline — per-MPN cache, quality scoring
├── emc/              # EMC pre-compliance (44 rules, 18 categories)
├── spice/            # SPICE simulation (ngspice/LTspice/Xyce)
├── kidoc/            # Engineering documentation generation
├── bom/              # BOM management
├── digikey/          # DigiKey API integration
├── mouser/           # Mouser API integration
├── lcsc/             # LCSC/JLCPCB parts (no auth required)
├── element14/        # element14/Newark/Farnell API
├── jlcpcb/           # JLCPCB fab rules and BOM/CPL format
└── pcbway/           # PCBWay fab rules
```

### Key files

| File | Purpose |
|---|---|
| `kicad/scripts/analyze_schematic.py` | S-expression parser + schematic analysis orchestrator (~9,300 LOC) |
| `kicad/scripts/signal_detectors.py` | Core signal path detectors: regulators, filters, opamps, dividers, crystals, protection (~4,400 LOC) |
| `kicad/scripts/domain_detectors.py` | Domain-specific detectors: Ethernet, USB-C, BMS, motor drive, sensors, audio, LEDs, etc. (~6,100 LOC) |
| `kicad/scripts/validation_detectors.py` | Validation detectors: pull-ups, voltage mismatch, protocol buses, sequencing, feedback stability |
| `kicad/scripts/analyze_pcb.py` | PCB layout analysis: footprints, tracks, vias, zones, DFM, assembly checks, connectivity graph |
| `kicad/scripts/analyze_gerbers.py` | Gerber/Excellon verification |
| `kicad/scripts/cross_analysis.py` | Schematic + PCB cross-domain checks |
| `kicad/scripts/finding_schema.py` | Rich finding factory, `Det` constants, consumer helpers, `trust_summary` aggregation |
| `kicad/scripts/output_filters.py` | Stage/audience filtering for all analyzers |
| `kicad/scripts/kicad_utils.py` | Shared utilities: component classification, value parsing, net detection, switching frequencies |
| `kicad/scripts/kicad_types.py` | `AnalysisContext` dataclass — shared state for all detectors |
| `kicad/scripts/sexp_parser.py` | S-expression parser shared by schematic and PCB analyzers |
| `emc/scripts/emc_rules.py` | 44 EMC rule implementations |
| `emc/scripts/emc_formulas.py` | Radiation formulas, harmonic analysis, PDN impedance |

### Running the scripts directly

```bash
# Schematic analysis
python3 skills/kicad/scripts/analyze_schematic.py <file>.kicad_sch
python3 skills/kicad/scripts/analyze_schematic.py <file>.kicad_sch --output analysis.json

# PCB layout analysis
python3 skills/kicad/scripts/analyze_pcb.py <file>.kicad_pcb
python3 skills/kicad/scripts/analyze_pcb.py <file>.kicad_pcb --full --output pcb.json

# Gerber verification
python3 skills/kicad/scripts/analyze_gerbers.py <gerber_dir>/

# EMC pre-compliance (requires schematic + PCB JSON)
python3 skills/emc/scripts/analyze_emc.py --schematic sch.json --pcb pcb.json

# Thermal analysis
python3 skills/kicad/scripts/analyze_thermal.py --schematic sch.json --pcb pcb.json
```

All scripts exit 0 on success. Schematic and PCB analyzers produce JSON to stdout (or to a file with `--output`). EMC and thermal produce a structured risk report.

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for the full contributor guide. Summary below.

### Zero-dependency policy

All analysis scripts use Python 3.10+ standard library only. This is a hard requirement — no `pip install`, no Docker, no KiCad installation needed. Optional dependencies (`requests`, `playwright`) are only used for datasheet downloading and web scraping fallbacks, and are never imported by the core analysis path.

### Code style

- **Python 3.10+ compatibility** — use `from __future__ import annotations` for modern type hints where needed.
- **No external dependencies** in analysis scripts — stdlib only.
- **Functions over classes** — detectors are plain functions that take `AnalysisContext` and return lists.
- **Inline equation comments** — tag formulas with `# EQ-NNN: formula_name (source)` so the harness can track them. Always include a `# Source:` citation line referencing a textbook, app note, or standard.
- **No dead code** — if it is not called, delete it.

### Writing a signal detector

Detectors live in `signal_detectors.py` (core circuit analysis) or `domain_detectors.py` (application-level). Each follows the same pattern:

```python
def detect_my_circuit(ctx: AnalysisContext, prior_results=None) -> list[dict]:
    findings = []
    for comp in ctx.components:
        if not _is_candidate(comp):
            continue
        neighbors = _get_net_components(ctx, net_name, comp["reference"])
        # compute, check, append
        findings.append({
            "type": "my_circuit",
            "reference": comp["reference"],
            "severity": "WARNING",  # INFO, WARNING, or CRITICAL
            "details": { ... }
        })
    return findings
```

Register it in `analyze_schematic.py`'s `analyze_signal_paths()` function. See [CONTRIBUTING.md](CONTRIBUTING.md) for the full `AnalysisContext` reference and EMC rule conventions.

### Adding a skill

1. Create `skills/<name>/SKILL.md` with YAML frontmatter (`name`, `description`, trigger phrases).
2. Add scripts to `skills/<name>/scripts/`.
3. Add a symlink in `.agents/skills/`: `ln -s ../../skills/<name> .agents/skills/<name>`.
4. Update the install lists in this README (both Claude Code and Codex sections).
5. Validate with `claude plugin validate .`.

Keep SKILL.md language agent-neutral — use "the agent" instead of "Claude", "use web search" instead of tool names.

### Submitting a PR

1. Fork the repo and create a feature branch.
2. Run the analysis scripts on at least one real KiCad project to sanity-check.
3. Run the test harness if you have it set up (see [Testing](#testing)).
4. Open a PR — the GitHub Action runs deterministic analysis as a CI check.

For changes to signal detectors or EMC rules, include in the PR description: how many corpus repos the detector fires on (if known), any false positive mitigation, and the primary source for any new formulas or thresholds.

---

## Testing

The full test harness lives in a separate repo: [cherryhardware-testharness](https://github.com/dropio12/cherryhardware-testharness) — a corpus of 5,829 real-world KiCad projects spanning hobby boards, production hardware, motor controllers, RF frontends, BMS, IoT, audio, and more. KiCad 5 through 10.

| Metric | Value |
|---|---|
| Repos in corpus | 5,800+ |
| Schematic files analyzed | 6,845 (100% success) |
| PCB files analyzed | 3,498 (99.9%) |
| Gerber directories analyzed | 1,050 (100% success) |
| Regression assertions | 2M+ at 100% pass rate |
| Equations tracked and verified | 86 with source citations |
| Bugfix regression guards | 67 (no fixed bugs have returned) |

```bash
# Clone the harness
git clone https://github.com/dropio12/cherryhardware-testharness.git

# Run analyzers across full corpus
python3 run/run_schematic.py --jobs 16
python3 run/run_emc.py --jobs 16

# Run regression assertions
python3 regression/run_checks.py --type schematic
python3 regression/run_checks.py --type emc
```

The target is 100% pass rate across all assertion types. Any regression should be investigated — not suppressed. If your change intentionally alters analyzer output (new fields, corrected calculations), re-seed only the assertions your change affects and verify the new values are correct before committing.

For full methodology and reproducibility instructions, see [VALIDATION.md](VALIDATION.md).

---

## Why KiCad?

KiCad is fully open-source, cross-platform, backed by CERN, and its file format is clean, human-readable S-expressions. No proprietary binary blobs. No vendor lock-in. This means an AI agent can read KiCad files directly, trace every net, and reason about a design at the same level a human engineer would — no export plugins, no intermediary formats.

---

## License

MIT — see [LICENSE](LICENSE). By contributing, you agree that your contributions will be licensed under the same terms.

See [CHANGELOG.md](CHANGELOG.md) for the full release history.

---

*Built with [Claude Code](https://docs.anthropic.com/en/docs/claude-code) and [OpenAI Codex](https://github.com/openai/codex).*
