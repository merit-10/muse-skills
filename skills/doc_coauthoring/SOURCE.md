# Source and installation record

- Installed: 2026-12-11 (Asia/Taipei), at the user request to install the skill from the GitHub link below.

- Source: https://github.com/anthropics/skills/tree/main/skills/doc-coauthoring

- Repository state read at install: main ref c82f95bc9d46711013adb11f692bcd915f559ce0.

- Files installed, with git blob hashes at install:
- skills/doc-coauthoring/SKILL.md blob a5a69839ef4a161131d80b6daef10037a9686f4a (? bytes)

- License: The upstream folder carries no LICENSE.txt. The repository README describes the repository example skills as open source under Apache 2.0, and the Apache 2.0 text from the sibling document skills is kept beside this file as LICENSE.txt for reference.

- Adaptation for Muse: the original YAML frontmatter moved into skill.yaml with the Muse snake_case name doc_coauthoring, and the upstream body is preserved. A Muse installation notes section was added after the title, covering the boundary with the Muse documents skill, absolute script paths, dependency checks, untrusted file handling and visual verification. A Source section and an Available connectors section in the Muse format close the file. Scripts, schemas and templates are copied verbatim.

- Safety review at install: scripts were searched for network calls, credential handling, destructive commands and dynamic code execution. Findings were XML namespace constants, a LibreOffice subprocess helper with a local socket shim for sandboxed environments, and ordinary file handling for document packages. No network requests, credential use or destructive operations were found. Scripts were tested on locally created sample files before the skill was reported ready.

- Updating: re-read the source directory on GitHub, compare blob hashes with the values above, and re-apply the same adaptation when the upstream SKILL.md hash changes.
