# Designer handoff

## Files created
- `output/image_prompt.md` — detailed 16:9 hero-image prompt with labeled sections, negative prompt, one-sentence alt text, and a combined copy-ready prompt.
- `output/diagram.svg` — standalone five-step StudyLoop flow diagram.

## Design decisions
- The image prompt uses soft editorial photography, morning library light, and a student and study materials grouped to the right so the left third remains available for a headline.
- The diagram uses a horizontal five-card flow with directional arrows, a Sunrise Yellow final step, and the requested exact step labels and supplied sub-labels.
- Both deliverables specify/use the shared palette: Deep Indigo `#23305E`, Loop Teal `#2A9D8F`, Sunrise Yellow `#F4C95D`, Soft Coral `#E76F51`, and Warm Paper `#FAF7F0`. No additional tints or shades were introduced in the diagram.
- Diagram text uses Deep Indigo on Warm Paper or Sunrise Yellow; the final step number uses Warm Paper on Deep Indigo. These text/background pairs meet WCAG AA contrast. Teal and coral are used only as non-text accents; teal is not used as a text background.
- The image prompt excludes readable screen or paper content, device branding, robots, grades, cramming, and watermarks, and stays within the supplied product facts.

## Validation
- Parsed `output/diagram.svg` successfully with PowerShell's .NET `System.Xml.XmlDocument` XML parser (`XML parse: OK`). The requested Python command could not run because `python.exe` and `py.exe` are unavailable in this environment.
- Confirmed the SVG uses `viewBox="0 0 800 500"`, includes root-level `<title>` and `<desc>` first, and uses generic font stacks. All diagram text is 14px or larger.

## Reviewer notes
- The diagram communicates the sequence Syllabus → Schedule → Focus sessions → Reminders → Ready for exams.
- Only the studyloop.example.com footer is included as text; the illustration prompt itself asks the image generator for no readable text or logos.
