# Canvas Design

## Create the design philosophy first

- Create a visual philosophy before making any artwork. Express the philosophy through form, space, color and composition, with images, graphics, shapes and patterns carrying the meaning and minimal text serving as a visual accent.

- Name the movement in one or two words, such as Brutalist Joy, Chromatic Silence or Metabolist Dreams. Articulate the philosophy in 4 to 6 concise paragraphs covering space and form, color and material, scale and rhythm, composition and balance, and visual hierarchy.

- Mention each design aspect once, and add depth instead of repeating a point about color, space or type. Keep the philosophy specific about aesthetic direction and open enough for interpretive choices during production.

- Stress craftsmanship throughout the philosophy. State that the final work must look meticulously crafted, labored over with care, and produced at master level execution.

- Write the philosophy as a standalone .md file and deliver it with the finished artwork. Keep the philosophy free of the specific commission so it can guide the visual expression on its own terms.

## Deduce the subtle reference

- Identify the subtle conceptual thread inside the user request before creating the canvas. Weave that reference into form, color and composition so someone familiar with the subject feels it intuitively, while everyone else still experiences a masterful composition.

- Keep the reference refined and unannounced. Let the philosophy provide the aesthetic language and the deduced topic provide the quiet conceptual core.

## Express the philosophy on canvas

- Produce one single page, highly visual, design forward piece as a .png or .pdf file, unless the user asks for more pages. Create original visual design, and never copy an existing artist work.

- Build the piece with code in this environment, using Python imaging or PDF tools, and use the bundled fonts in [canvas-fonts](~/workspace/custom-skills/canvas_design/canvas-fonts/) when the design needs Latin type. Each bundled font keeps its OFL license file beside it.

- Check script coverage before setting type. The bundled fonts cover Latin scripts, so for Traditional Chinese or other CJK text use a CJK font with a license that permits the use, and verify every character renders instead of falling back to missing glyph boxes.

- Use repeating patterns, precise shapes and layered marks to build meaning through patient repetition. Anchor the piece with simple phrases or details placed subtly, inside a limited and cohesive color palette.

- Treat text as a contextual visual element. Let the context decide between whisper quiet labels and bold typographic gestures, keep type thin by default, and integrate typography into the artwork itself when the piece is abstract.

- Keep text the brief requires, such as a date, place or title on a poster, as essential text. Make required text legible at the size the piece will be seen, and let the philosophy govern how that text sits in the composition.

- Contain every element inside the canvas boundaries with proper margins. Check that nothing falls off the page, nothing overlaps unintentionally, and every element has breathing room and clear separation.

## Refine before delivering

- Inspect the rendered artwork visually before delivering it. Read the produced image or render the PDF page to an image, and check composition, spacing, color, type rendering and margins against the philosophy.

- Take a refinement pass on what exists instead of adding more graphics. Make the composition more cohesive and more crisp, and remove an element when removal strengthens the piece.

- Deliver the final .png or .pdf file together with the design philosophy .md file, attached in the reply that claims the work done.

- Create additional pages only when the user asks. Give each added page a distinct twist on the same philosophy, bundle the pages in one .pdf or several .png files, and let the sequence tell a tasteful story.

## Available connectors

- [Canva](/opt/hatch/connectors/canva/CONNECTOR.md) for turning a finished canvas direction into editable social formats and resized exports when the user needs editable versions.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Pair this skill with [Theme Factory](~/workspace/custom-skills/theme_factory/SKILL.md) when a series of pieces must share one palette and font system.

- Present two philosophy directions for the user to choose between when the commission is open ended, instead of committing the whole production to one untested direction.

- Produce a small proof at final size before the full piece when text legibility or print scale is uncertain.

## Source

Adapted for Muse from [anthropics/skills](https://github.com/anthropics/skills) under the Apache License 2.0. Changes from the upstream file are documented in SOURCE.md in this folder, and the full license text is in LICENSE.txt.
