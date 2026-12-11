# Source and installation record

- Installed: 2026-12-11 (Asia/Taipei), at the user request to install the skill from the GitHub link below.

- Source: https://github.com/coreyhaines31/marketingskills/tree/main/skills/cro

- Repository state read at install: main ref 0e8a5183e8c9837db26a5645cdb536912c548ceb. Upstream skill version 2.2.1.

- Files installed, with git blob hashes at install:
- skills/cro/SKILL.md blob 9022ca8348d34b1e4dc6fbc189e0a717c2701f51 (None bytes)
- skills/cro/references/experiments.md blob abc31c716ec966c9c6c9a12ca3e8b076ce3ea320 (None bytes)
- skills/cro/references/form.md blob 1f7854b76acb62407c68cd3c4564feb980e3aa05 (None bytes)
- skills/cro/references/screen-simplification.md blob 54b0b76ec64a8cbc7271aa385b9c24ca9eba5d9a (None bytes)
- skills/cro/scripts/screen-counts.mjs blob 116044ed334e645ac3ac30e2d33e213e28f8d3ee (None bytes)

- License: MIT License, Copyright (c) 2025 Corey Haines. The LICENSE file is kept verbatim beside this file. The cro screen counts script carries its own MIT notice in its header.

- Adaptation for Muse: the upstream YAML frontmatter moved into skill.yaml, and the upstream body is preserved. A Muse installation notes section was added after the title, covering approval boundaries, honesty guardrails, credential handling, tool routing in Muse, and which sibling skills are installed. An Available connectors section in the Muse format closes the file. Reference files are copied verbatim. The upstream evals folder was not installed, since eval cases are test material rather than skill instructions.

- Safety review at install: the skill text and references were searched for credential handling, network calls, destructive commands and deceptive marketing instructions. Findings were ordinary documentation links, public endpoint examples in the social listening reference, and provider credential mentions in the emails tool section, each addressed by the installation notes. The only executable file across these skills is the cro screen counts script, which reads local text files with zero dependencies.

- Updating: re-read the source directory on GitHub, compare blob hashes with the values above, and re-apply the same adaptation when the upstream SKILL.md hash changes.
