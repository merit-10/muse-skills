# Source and installation record

- Installed: 2026-12-11 (Asia/Taipei), at the user request to install the skill from the GitHub link below.

- Source: https://github.com/coreyhaines31/marketingskills/tree/main/skills/emails

- Repository state read at install: main ref 0e8a5183e8c9837db26a5645cdb536912c548ceb. Upstream skill version 2.2.4.

- Files installed, with git blob hashes at install:
- skills/emails/SKILL.md blob 12bfa1a5839eb5328fe0305c5831fb70e300e95b (None bytes)
- skills/emails/references/copy-guidelines.md blob 499bec28384a3817620f18963dd85f01379ecd2f (None bytes)
- skills/emails/references/email-types.md blob dd6124051517e98d0550f7e35477b428ef5b81f6 (None bytes)
- skills/emails/references/price-change-sequence.md blob 289e5ed2fb3fcffe2620c0d92d8ce68c088480b8 (None bytes)
- skills/emails/references/sequence-templates.md blob 6146dd36af0200ee35213091fc51dbc9bbf5750e (None bytes)

- License: MIT License, Copyright (c) 2025 Corey Haines. The LICENSE file is kept verbatim beside this file. The cro screen counts script carries its own MIT notice in its header.

- Adaptation for Muse: the upstream YAML frontmatter moved into skill.yaml, and the upstream body is preserved. A Muse installation notes section was added after the title, covering approval boundaries, honesty guardrails, credential handling, tool routing in Muse, and which sibling skills are installed. An Available connectors section in the Muse format closes the file. Reference files are copied verbatim. The upstream evals folder was not installed, since eval cases are test material rather than skill instructions.

- Safety review at install: the skill text and references were searched for credential handling, network calls, destructive commands and deceptive marketing instructions. Findings were ordinary documentation links, public endpoint examples in the social listening reference, and provider credential mentions in the emails tool section, each addressed by the installation notes. The only executable file across these skills is the cro screen counts script, which reads local text files with zero dependencies.

- Updating: re-read the source directory on GitHub, compare blob hashes with the values above, and re-apply the same adaptation when the upstream SKILL.md hash changes.
