# Task: Designer: Visuals for the "Current Movies" Package

Status: approved

## Request
The founder asked for a content package on **current movies**. Today's date is **2026-12-04**. The Writer is drafting a blog post titled roughly **"What's Worth Watching This December: Your 2026 Holiday Movie Guide."** It recommends 4–6 films in theaters now and is aimed at casual US moviegoers aged 18–40, in a friendly and enthusiastic tone.

Your visuals must work **no matter which films the Writer picks**. Do not reference specific movie titles.

## Shared Visual Direction
- Mood: warm, inviting, festive, cinematic.
- Palette: deep midnight navy (`#141B2D`), theater red (`#B3262E`), marquee gold (`#F2B84B`), and off-white (`#F7F3EA`). You may add neutral tints of these colors.
- Use this palette in both deliverables so they look like one package.

## Deliverables

### 1. `output/image_prompt.md`
A detailed prompt for an AI image generator, to be used as the blog's hero image (landscape, 16:9). It must specify:
- **Subject and scene:** a cozy, festive moviegoing moment, e.g. friends in a vintage theater lobby or auditorium, with a glowing marquee, popcorn, and subtle holiday lights.
- **Composition:** the camera angle, the focal point, and space for a headline overlay, such as the left third or the top band.
- **Style:** e.g. cinematic photography or painterly illustration (pick one and commit), plus lighting and color grading tied to the palette above.
- **Mood:** state it explicitly.
- **Negative prompt / exclusions:** no real actors or celebrity likenesses, no real movie posters, logos, studio or theater-chain branding, or copyrighted characters, and no legible text except an optional blank or generic marquee.
- Also include a 1-sentence alt text for the final image.

### 2. `output/diagram.svg`
A simple flowchart titled **"Pick Your Movie Night"**. It shows the guide's key benefit: matching a film to your mood in seconds.
- Flow: a start node (e.g. "What are you in the mood for?") branches into four mood nodes, and each mood node leads to a genre suggestion:
  - **Thrill** → Action / Horror
  - **Laugh** → Comedy
  - **Feel** → Drama / Awards contenders
  - **Escape** → Animation / Fantasy / Sci-fi
- Add a short footer line: "Find this month's picks in the guide."
- Technical requirements:
  - Valid, standalone SVG with `viewBox="0 0 800 500"`. It must render in a browser with no external fonts, images, or scripts.
  - Include `<title>` and `<desc>` elements for accessibility.
  - Use generic font stacks only, e.g. `font-family="Helvetica, Arial, sans-serif"`. Body text must be at least 14px.
  - Use the palette above, with enough contrast that all text is easy to read.
  - Keep the markup clean: no editor metadata and no unused definitions.

## Coordination
The Writer may tag each film with one of the moods **Thrill / Laugh / Feel / Escape**, so keep those four labels exactly as written.

## Acceptance Criteria
- [ ] `output/image_prompt.md` covers subject, composition, style, mood, exclusions, aspect ratio, and alt text.
- [ ] `output/diagram.svg` is valid SVG, matches the flow above, uses the palette, and is readable at 800×500.
- [ ] No specific film titles, real people, or brand marks appear in either deliverable.
- [ ] `.ai/handoff/designer.md` lists the files created, your design decisions, and any notes for the Reviewer.
- [ ] This file's status is set to `in_progress` when you start and `done` when you finish.

