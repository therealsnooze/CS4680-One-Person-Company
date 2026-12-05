# Task: Writer: "Current Movies" Content Package

Status: approved

## Request
The founder asked for a content package on **current movies**. Today's date is **2026-12-04**. "Current" means films that are in theaters now or that open in theaters on or before 2026-12-31.

Working title: **"What's Worth Watching This December: Your 2026 Holiday Movie Guide"** (you may improve it).

## Audience
General moviegoers in the US, ages 18–40. They are casual fans deciding what to see this weekend or over the holidays, not film critics.

## Tone
Friendly, enthusiastic, and conversational. Do not include spoilers: describe the setup only, never plot twists or endings. Do not use insider jargon.

## Deliverables

### 1. `output/blog_post.md`
- Length: 550–650 words, not counting the title.
- Structure:
  - An H1 title.
  - A short hook intro of 2–3 sentences.
  - **4–6 film picks.** Each pick gets an H2 with the film title and its release year, then one paragraph that covers the genre, the premise in one or two spoiler-free sentences, why it's worth seeing, and who it's best for (e.g. "date night", "family with kids", "horror fans").
  - Include a mix of genres: at least one family/animated film, one crowd-pleaser or blockbuster, and one smaller or awards-season film.
  - A closing paragraph with a clear call to action, e.g. inviting readers to share what they're watching.
- Use Markdown only (headings, paragraphs, bold or italics). Do not include images or embeds.

### 2. `output/social_snippets.md`
Write three snippets, each under its own heading:
1. **X/Twitter #1:** a teaser for the guide. At most 280 characters, including hashtags. Use 1–2 hashtags.
2. **X/Twitter #2:** highlight one specific pick from the post. At most 280 characters. Use 1–2 hashtags.
3. **LinkedIn:** 80–150 words. Take a slightly more reflective angle, such as why the holiday season matters for theaters or for shared experiences. Use a professional but warm voice, at most 3 hashtags, and end with a question to drive comments.

Put a character count (X) or word count (LinkedIn) after each snippet.

## Factual Accuracy (critical)
- **Only name films you have verified** are in theaters now or open in theaters by 2026-12-31. Use web search to confirm each title, its release date, and its basic premise.
- In `.ai/handoff/writer.md`, list a source URL for every film you name, with its confirmed release date.
- If you cannot verify a film, leave it out. Do not guess at titles, dates, cast, box-office figures, or ratings.
- If you cannot verify at least 4 films, stop. Note the problem in your handoff and set your status to `done` so that the Coordinator can decide what to do.

## Coordination
- The Designer is working in parallel on a hero-image prompt and an SVG "how to pick your movie night" flowchart that sorts films by mood: **Thrill / Laugh / Feel / Escape**. It would help if you tagged each pick with one of these moods, e.g. *Mood: Escape*. This is optional, but it ties the package together.

## Acceptance Criteria
- [ ] `output/blog_post.md` exists, is 550–650 words, and follows the structure above.
- [ ] It has 4–6 picks with a genre mix, no spoilers, and a closing call to action.
- [ ] `output/social_snippets.md` contains all three snippets, and each is within its platform's limits.
- [ ] Every named film is verified, with a source listed in the handoff.
- [ ] There are no grammar or spelling errors.
- [ ] `.ai/handoff/writer.md` lists the files created, the film sources, the word and character counts, and any notes for the Reviewer.
- [ ] This file's status is set to `in_progress` when you start and `done` when you finish.


