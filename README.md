# Muse Custom Skills

Personal backup of the Muse custom skills installed for Cedar on 2026-12-11. Ten skills are included. Each skill lives in `skills/<name>/` with `SKILL.md`, `skill.yaml`, its license file, reference files, and a `SOURCE.md` recording the upstream source, pinned commit, file hashes, adaptation notes and safety review.

## Skills

| Skill | What it does | Upstream |
|---|---|---|
| frontend_design | Distinctive, intentional visual design for new or reshaped UI | anthropics/skills |
| theme_factory | Preset and custom color and font themes for artifacts | anthropics/skills |
| canvas_design | Original poster and visual art creation from a design philosophy | anthropics/skills |
| copywriting | Page copy with supportable claims | coreyhaines31/marketingskills |
| cro | Conversion rate optimization analysis for pages and forms | coreyhaines31/marketingskills |
| emails | Automated email sequence design | coreyhaines31/marketingskills |
| social | Organic social content, calendars and listening | coreyhaines31/marketingskills |
| doc_coauthoring | Three stage co-authoring workflow with reader testing | anthropics/skills |
| docx | Word .docx creation, editing, tracked changes and validation | anthropics/skills |
| xlsx | Spreadsheet creation and editing with verified recalculation | anthropics/skills |

## Restore into Muse

Copy a skill folder into `~/workspace/custom-skills/<name>/`. Muse reads `skill.yaml` for the skill identity and `SKILL.md` for the instructions. Binary assets (fonts and the theme showcase PDF) restore from the pinned upstream commit listed in [BINARY-ASSETS.md](BINARY-ASSETS.md), verified against the hashes there. The docx skill needs its npm dependency once per machine: run `npm install docx` inside `skills/docx/` (node_modules is not stored in this repository).

## Licenses

- Anthropic skills: Apache License 2.0, kept in each skill folder as `LICENSE.txt`. Bundled fonts carry their own OFL license files.
- Marketing skills: MIT License, Copyright (c) 2025 Corey Haines, kept in each skill folder as `LICENSE`.

Adaptations for Muse are documented in each `SOURCE.md`: frontmatter moved to `skill.yaml`, approval and honesty guardrails added, and tool routing adjusted to Muse connectors.
