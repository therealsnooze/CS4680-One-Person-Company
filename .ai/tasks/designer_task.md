# Task: Designer: StudyLoop Launch Visuals

Status: approved

## Request
The founder is launching **StudyLoop**, a new app, and needs a launch content package. The Writer is drafting a launch blog post and social snippets in parallel. You are building the blog's hero-image prompt and a "how StudyLoop works" diagram.

## Fact Sheet (the ONLY facts you may use)
- **Product:** StudyLoop, a study planner for college students.
- **What it does:** turns a course syllabus into a week-by-week study schedule, runs focus sessions with a built-in timer, and sends reminders before exams and deadlines.
- **Key benefit:** students stop cramming because their study time is spread across the semester automatically.
- **Platforms:** iOS, Android, and web. There is **no desktop app**.
- **Price:** free plan (up to 3 courses); StudyLoop Plus is $4.99/month (unlimited courses + Google Calendar sync).
- **Launch date:** January 12, 2027 (start of spring semester).
- **Website:** studyloop.example.com
- **StudyLoop does NOT include** AI tutoring, homework answers, or grade tracking.

Do not depict or describe anything outside this list (e.g. no AI tutor or robot, no grade charts or report cards, no desktop app window).

## Audience and Tone
- US college students, ages 18â€“24 (secondary: academic advisors).
- Friendly, upbeat, practical. Calm and organized, not frantic. No hype.

## Core Message (shared with the Writer)
**Syllabus â†’ Schedule â†’ Focus sessions â†’ Reminders â†’ Ready for exams.** StudyLoop spreads your study time across the semester so you stop cramming.

## Shared Palette (use in BOTH deliverables, same hex values)
| Name | Hex | Use |
|------|-----|-----|
| Deep Indigo | `#23305E` | primary dark, headings, dark text |
| Loop Teal | `#2A9D8F` | primary accent, step nodes |
| Sunrise Yellow | `#F4C95D` | highlight, final "Ready" step |
| Soft Coral | `#E76F51` | secondary accent, sparingly |
| Warm Paper | `#FAF7F0` | background, light text |

You may use tints/shades of these, but list any you add in your handoff. Check contrast: text must meet WCAG AA (4.5:1) against its background. Do not put white text on yellow or teal unless you verify it passes; pick dark indigo text when unsure.

## Deliverables

### 1. `output/image_prompt.md`
A prompt for an AI image generator for the blog **hero image, 16:9 landscape**. Include clearly labeled sections:
- **Subject:** a calm, organized study moment for a US college student (e.g. a student at a campus library table or dorm desk early in the semester, a phone or laptop showing an abstract week-by-week planner, a timer, coffee, a syllabus page). The feeling is "on top of it," not stressed.
- **Composition:** camera angle, focal point, and clear empty space for a headline overlay (e.g. the left third). State 16:9.
- **Style:** pick one (e.g. soft editorial photography OR flat/semi-flat illustration) and commit.
- **Lighting.**
- **Color palette:** list the hex values above by name.
- **Mood:** state it explicitly.
- **Negative prompt:** no legible text, numbers, or UI copy on screens or paper (abstract shapes/blocks only); no logos or brand marks (including phone/laptop makers); no real people or celebrity likenesses; no robots or AI imagery; no grade sheets, report cards, or test scores; no messy all-nighter/cramming scene; no watermark.
- **Alt text:** exactly one sentence.

Optionally include a one-line combined prompt string ready to paste into a generator.

### 2. `output/diagram.svg`
A simple flow diagram showing how StudyLoop works, left to right (or a clean zig-zag if it fits better):
**Syllabus â†’ Schedule â†’ Focus sessions â†’ Reminders â†’ Ready for exams**
- Use exactly those five step labels. You may add a short sub-label under each, but it must come from the fact sheet:
  - Syllabus: "Add your course syllabus"
  - Schedule: "Week-by-week study plan"
  - Focus sessions: "Built-in timer"
  - Reminders: "Before exams and deadlines"
  - Ready for exams: "No more cramming"
- Include a title (e.g. "How StudyLoop Works") and a footer with `studyloop.example.com`.
- Technical requirements:
  - Valid, standalone SVG with `xmlns="http://www.w3.org/2000/svg"` and `viewBox="0 0 800 500"`. No external fonts, images, links, or scripts.
  - Include `<title>` and `<desc>` as the first children of the root `<svg>`.
  - Generic font stacks only, e.g. `font-family="Helvetica, Arial, sans-serif"`. **All text â‰¥ 14px.**
  - Use only the shared palette (plus any tints you list).
  - All text must fit inside its shape and inside the viewBox. Check this.
  - Clean markup: no editor metadata, no unused `<defs>`.
  - Validate it parses as XML (e.g. `python -c "import xml.etree.ElementTree as E; E.parse('output/diagram.svg')"`) and note the result in your handoff.

## Handoff (`.ai/handoff/designer.md`)
List the files you created, your design decisions (style choice, layout, palette usage, contrast checks), the validation result, and any notes for the Reviewer.

## Acceptance Criteria
- [ ] `output/image_prompt.md` covers subject, composition with headline space, 16:9, style, lighting, palette (hex), mood, negative prompt, and one-sentence alt text.
- [ ] `output/diagram.svg` is valid, standalone, `viewBox="0 0 800 500"`, has `<title>` and `<desc>`, uses generic fonts, all text â‰¥14px, and shows the five steps in order with exact labels.
- [ ] Both deliverables use the shared palette above, with readable contrast.
- [ ] Nothing contradicts or goes beyond the fact sheet. Product name is exactly "StudyLoop."
- [ ] `.ai/handoff/designer.md` is complete.
- [ ] This file's status is `in_progress` when you start and `done` when you finish.

