# Source and installation record

- Installed: 2026-12-11 (Asia/Taipei), at the user request to install the skill from the GitHub link below.

- Source: https://github.com/coreyhaines31/marketingskills/tree/main/skills/social

- Repository state read at install: main ref 0e8a5183e8c9837db26a5645cdb536912c548ceb. Upstream skill version 2.7.1.

- Files installed, with git blob hashes at install:
- skills/social/SKILL.md blob c552ce1ad653ae46daa143add7493028dcc62e29 (None bytes)
- skills/social/references/carousel-frameworks.md blob 0243efa4d5572b119030284baa2a9809a3cb0521 (None bytes)
- skills/social/references/chinese-platforms.md blob 91b9104edfaf11d0d1d3e9715c72a4297f090cd9 (None bytes)
- skills/social/references/listening-sources-template.md blob 24dd42f855291135fbdf723f26658a44632545b8 (None bytes)
- skills/social/references/listening.md blob 7d78458f9ab28c6115b53231763a9cc3289bda28 (None bytes)
- skills/social/references/platform-limits.md blob b75ab1c6d79f591a22ccf8fad7af2d2c3de10456 (None bytes)
- skills/social/references/platforms.md blob ed4408a0e601a234bf51632b631a07f1ac83c715 (None bytes)
- skills/social/references/post-templates.md blob 10be33fe2104b3b984902deaa285d89963e18702 (None bytes)
- skills/social/references/reverse-engineering.md blob 6d6b8f9d8a497fbefd9ab17f5a4d281c7035edf9 (None bytes)
- skills/social/references/ship-post.md blob 6e9818ebe4ed2d6ea4b4f1c75e5ccd51f21e4fb2 (None bytes)
- skills/social/references/short-form-video.md blob ffa6c24b873c572a392649daa2e8fb3f42c28273 (None bytes)
- skills/social/references/x-algorithm.md blob af6aef741f893d644ec4d56617c1f8ace3ee82c1 (None bytes)

- License: MIT License, Copyright (c) 2025 Corey Haines. The LICENSE file is kept verbatim beside this file. The cro screen counts script carries its own MIT notice in its header.

- Adaptation for Muse: the upstream YAML frontmatter moved into skill.yaml, and the upstream body is preserved. A Muse installation notes section was added after the title, covering approval boundaries, honesty guardrails, credential handling, tool routing in Muse, and which sibling skills are installed. An Available connectors section in the Muse format closes the file. Reference files are copied verbatim. The upstream evals folder was not installed, since eval cases are test material rather than skill instructions.

- Safety review at install: the skill text and references were searched for credential handling, network calls, destructive commands and deceptive marketing instructions. Findings were ordinary documentation links, public endpoint examples in the social listening reference, and provider credential mentions in the emails tool section, each addressed by the installation notes. The only executable file across these skills is the cro screen counts script, which reads local text files with zero dependencies.

- Updating: re-read the source directory on GitHub, compare blob hashes with the values above, and re-apply the same adaptation when the upstream SKILL.md hash changes.
