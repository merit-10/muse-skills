# Source and installation record

- Installed: 2026-12-11 (Asia/Taipei), at the user request to install the skill from the GitHub link below.

- Source: https://github.com/anthropics/skills/tree/main/skills/frontend-design

- Repository state read at install: main ref c82f95bc9d46711013adb11f692bcd915f559ce0. SKILL.md blob a5333457c414d20d625f307df945842c0952ecc3 (9390 bytes). LICENSE.txt blob f433b1a53f5b830a205fd2df78e2b34974656c7b (10174 bytes). Latest commit touching SKILL.md at install: 41bbe19d1a1a7eaab5e7bb9050a417e5c6cffc8f, "Update frontend-design skill to avoid generic design defaults (#1713)", 2026-09-03.

- Verification: both files were read through the GitHub connector and their git blob hashes were recomputed locally. Both hashes matched the hashes GitHub listed for the directory.

- License: Apache License 2.0. LICENSE.txt is kept verbatim beside this file, as the license requires a copy to travel with the work.

- Adaptation for Muse: the original YAML frontmatter (name frontend-design, description, license pointer) moved into skill.yaml with the Muse snake_case name frontend_design, and the body prose was converted into the Muse bullet format. Substantive guidance from the original is preserved. Muse specific additions are limited to treating a user supplied brand system as brief pinned direction, inspecting the rendered result at desktop and mobile widths, labeling placeholder copy, and the closing connector and alternatives sections the Muse skill format requires.

- Safety review at install: the source contains design guidance only. It contains no scripts, no commands to run, no network calls, no credential handling and no instructions to disclose user information.

- Updating: re-read the source directory on GitHub, compare blob hashes with the values above, and re-apply the same adaptation when the upstream SKILL.md hash changes.
