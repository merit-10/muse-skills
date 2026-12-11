# Theme Factory

## Show the choices first

- Show the user the theme showcase before applying any preset theme. Attach [theme-showcase.pdf](~/workspace/custom-skills/theme_factory/theme-showcase.pdf) in the reply so the user can see all 10 themes visually, and do not modify that file.

- Ask which theme to apply, and wait for explicit confirmation of the chosen theme before styling anything with it.

- Offer a custom theme built from the user established brand tokens as an equal option whenever the user already has a brand palette and typefaces. A preset theme never replaces an established brand system the user has approved.

## Know the preset themes

- Read the matching file in [themes](~/workspace/custom-skills/theme_factory/themes/) after the user chooses. Each file gives the color palette with hex codes, the header and body font pairing, and the visual identity the theme suits.

- Offer Ocean Depths for a professional and calming maritime direction, Sunset Boulevard for warm and vibrant sunset colors, and Forest Canopy for natural and grounded earth tones.

- Offer Modern Minimalist for a clean and contemporary grayscale direction, Golden Hour for a rich and warm autumnal palette, and Arctic Frost for a cool and crisp winter direction.

- Offer Desert Rose for soft and sophisticated dusty tones, Tech Innovation for a bold and modern tech direction, Botanical Garden for fresh and organic garden colors, and Midnight Galaxy for dramatic and cosmic deep tones.

## Apply the chosen theme

- Apply the chosen theme colors and fonts consistently across the whole artifact, whether it is a slide deck, a document, a report or an HTML page.

- Check contrast for every text and background pairing the theme creates, and adjust the pairing when body text falls short of accessible contrast. Keep the theme identity while fixing the pairing, and name any pairing you changed.

- Keep the theme visual identity intact across every page or section. Use the theme accent sparingly so hierarchy stays clear, and keep the original content and structure unless the user asked for content changes too.

- Inspect the finished artifact after applying the theme, and show the user the result in the same reply that claims it done.

## Create a custom theme when no preset fits

- Create a custom theme when none of the preset themes fit the artifact. Build it from the inputs the user provides, such as brand colors, typefaces, audience and mood.

- Give the custom theme a descriptive name in the same style as the presets, and write it as a theme file with the same fields the preset files use, covering palette hex codes, header and body fonts, and intended contexts.

- Show the custom theme to the user for review and verification before applying it. Apply it only after the user confirms it, following the same application steps as a preset.

- Save a confirmed custom theme the user wants to reuse in the themes folder, so later artifacts can apply it by name.

## Available connectors

- [Canva](/opt/hatch/connectors/canva/CONNECTOR.md) for applying a chosen theme inside editable Canva designs, brand templates and social exports.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Pair this skill with [Frontend Design](~/workspace/custom-skills/frontend_design/SKILL.md) when the artifact is a web page, so the theme tokens feed a subject grounded layout instead of decorating a generic one.

- Present the showcase and a short recommendation for the two or three themes closest to the brief, so the user chooses from a guided shortlist rather than from 10 equal options.

- Derive a custom theme from an existing artifact the user likes, by sampling its colors and fonts, when the user wants consistency with earlier work.

## Source

Adapted for Muse from [anthropics/skills](https://github.com/anthropics/skills) under the Apache License 2.0. Changes from the upstream file are documented in SOURCE.md in this folder, and the full license text is in LICENSE.txt.
