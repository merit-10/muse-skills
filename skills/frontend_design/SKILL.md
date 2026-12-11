# Frontend Design

## Ground the design in the subject

- Approach the work as a design lead hired to give this client a visual identity that is not mistaken for anyone else. Make deliberate and opinionated choices about palette, typography and layout for this brief, and take an aesthetic risk when the brief justifies it.

- Identify the product or subject matter before designing when the brief leaves it unstated, then confirm it with the user. Propose one concrete subject, its audience and the primary job the design must do.

- Use what memory holds about the user preferences and context as a hint for that proposal. Draw distinctive choices from the subject industry, materials and vernacular, since a design for a toy for girls aged 8 to 11 should look nothing like a dashboard for financial analysts.

- Build with the brief real content and subject matter throughout. Label placeholder copy as placeholder, and never present invented proof, clients or results as real.

- Treat a direction the brief pins down as the winning instruction, including a request for a look this skill calls a default. Treat an established brand system the user supplies the same way, and design inside it rather than replacing it.

## Make the visual choices

- Open a web design with the most characteristic thing in the subject world, in the form that fits it best, such as a headline, an image, an animation, a live demo or an interactive moment. Use a big number with a small label, supporting stats and a gradient accent only when that treatment is truly the best option, since it is the default.

- Let typography carry the personality of the page. Use one type family or two, and make two families clearly distinct from each other.

- Choose typefaces deliberately rather than reaching for the families you would pick on any project. Set a clear type scale with intentional weights, widths and spacing, and treat headline type as an active part of the design rather than a neutral carrier for words.

- Keep line lengths under 80 characters by default. Give serif text slightly longer lines and slightly more line height than sans serif text.

- Avoid accenting a single word or phrase in a headline with italics, bold or a different color. Avoid all caps labels and typographic labels placed above content without a job to do.

- Treat visual structure as information. Let outlines, borders, numbering, eyebrows, dividers and labels encode something true about the content instead of decorating it.

- Use numbered markers such as 01, 02 and 03 only when the content is a real sequence, such as a stepped process or a timeline. Check that sequence before adding the markers.

- Use motion the user did not trigger sparingly and only to draw attention. Prefer one orchestrated moment, such as a page load sequence or a single reveal, over fade and slide entrances on every section and hover transitions on every card.

- Welcome motion that answers a user action when it shows what changed, such as opening, expanding or confirming.

## Plan, review, build and critique

- Check the plan against the current defaults of generated design before building. Those defaults are a warm cream background near #F4F1EA with a high contrast serif display and a terracotta accent near #D97757, a near black background with one bright acid green or vermilion accent, a broadsheet layout with hairline rules and zero border radius, and the SaaS card kit of identical rounded cards with one radius, the same soft grey shadow and gradient washes as decoration.

- Watch for template chrome that appears whatever the subject. That chrome includes a tracked out all caps eyebrow above every heading, meta strings joined with middle dots, a word joined to a fragment with a spaced dash, tinted near black such as #0B0B0B or #111 standing in for black, a monospace face for small data labels, and an arrow appended to link and button text.

- Treat every trait in those defaults as legitimate for some briefs and as a default rather than a choice. Spend any axis the brief leaves free on a choice for this subject instead of on a default.

- Work in two passes. Brainstorm a short design plan first, as a compact token system covering color, type, layout and principles.

- Name the core palette with 4 to 6 hex values in that plan. Name the typefaces and the role each one plays.

- Describe the layout concept in one sentence, and sketch it with ASCII wireframes to compare options. State the alignment guidance, whether content sits left aligned, centered or justified.

- State the principles that make this page unique. Review the whole plan against the brief before building anything.

- Revise any part of the plan that reads like the generic default you would produce for a similar page, and say what you changed and why. Start writing code only after the plan reads as specific to this brief, then follow the revised plan.

- Structure CSS selectors with care so classes do not cancel each other out. Watch type based selectors against element based selectors, especially where padding and margin meet between sections.

- Spend boldness in one place. Let one element be the memorable thing, keep everything around it quiet and disciplined, and cut any decoration that does not serve the brief.

- Build to a quality floor without announcing it. Make the result responsive down to mobile, with visible keyboard focus, reduced motion respected, accessible contrast and a harmonious palette.

- Critique the work while building it, and inspect the rendered result at desktop and mobile widths where the environment allows. Remove one accessory before calling the design finished, and jot down what you tried so the next pass can try something new.

## Write the words as design

- Treat words in a design as content that helps people understand and use it, never as decoration. Ask what the design needs to say and how to say it in the way that best helps the person navigate.

- Write from the end user perspective, naming things in the simple language users understand rather than in system terms. Describe what something is or does in plain terms instead of selling it, and prefer specific and legible wording over clever wording.

- Use active voice by default, and make a call to action say exactly what happens, such as Save changes rather than Submit. Keep one action name through the whole flow, so a Publish button leads to a Published result.

- Treat failure and empty states as direction rather than mood. Explain what went wrong and how to fix it in the voice of the interface, without apology and without vagueness, and make an empty screen an invitation to act.

- Keep the tone conversational, with plain verbs, sentence case and no filler, matched to the brand and the audience. Give every written element exactly one job.

## Available connectors

- [Canva](/opt/hatch/connectors/canva/CONNECTOR.md) for brand templates, social assets and design exports when the design extends beyond the web page itself.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Present two or three directional candidates for the user to judge when the aesthetic direction is open, instead of applying one direction blind and iterating by swaps.

- Prototype one representative section first when the direction is untested, then extend the approved direction to the whole page.

- Reuse the user established brand tokens, typefaces and photo direction when they exist, and spend the originality budget on layout, hierarchy and one memorable element instead of on new brand colors.

## Source

Adapted for Muse from [anthropics/skills](https://github.com/anthropics/skills) under the Apache License 2.0. Changes from the upstream file are documented in SOURCE.md in this folder, and the full license text is in LICENSE.txt.
