# Source and installation record

- Installed: 2026-12-11 (Asia/Taipei), at the user request to install the skill from the GitHub link below.

- Source: https://github.com/coreyhaines31/marketingskills/tree/main/skills/copywriting

- Repository state read at install: main ref 0e8a5183e8c9837db26a5645cdb536912c548ceb. Upstream skill version 2.4.1.

- Files installed, with git blob hashes at install:
- skills/copywriting/SKILL.md blob 6a502950696c69d6d264d889c9f78bad044963f6 (None bytes)
- skills/copywriting/references/ai-tells.md blob 8202a2714de0ef8aa16ca07f0867478f33fa4461 (None bytes)
- skills/copywriting/references/copy-frameworks.md blob a902850cb233de9c37b3e7c9d5d6f11f75ff658f (None bytes)
- skills/copywriting/references/natural-transitions.md blob 5fba31a5d3bf0f35a9cc62605af5ceaa454a6186 (None bytes)

- License: MIT License, Copyright (c) 2025 Corey Haines. The LICENSE file is kept verbatim beside this file. The cro screen counts script carries its own MIT notice in its header.

- Adaptation for Muse: the upstream YAML frontmatter moved into skill.yaml, and the upstream body is preserved. A Muse installation notes section was added after the title, covering approval boundaries, honesty guardrails, credential handling, tool routing in Muse, and which sibling skills are installed. An Available connectors section in the Muse format closes the file. Reference files are copied verbatim. The upstream evals folder was not installed, since eval cases are test material rather than skill instructions.

- Safety review at install: the skill text and references were searched for credential handling, network calls, destructive commands and deceptive marketing instructions. Findings were ordinary documentation links, public endpoint examples in the social listening reference, and provider credential mentions in the emails tool section, each addressed by the installation notes. The only executable file across these skills is the cro screen counts script, which reads local text files with zero dependencies.

- Updating: re-read the source directory on GitHub, compare blob hashes with the values above, and re-apply the same adaptation when the upstream SKILL.md hash changes.
