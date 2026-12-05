# Task: Writer: StudyLoop Launch Content

Status: approved

## Request
The founder is launching **StudyLoop**, a new app, and needs a launch content package: a blog post and three social snippets. The Designer is building a matching hero-image prompt and a "how it works" diagram in parallel.

## Fact Sheet (the ONLY facts you may use)
- **Product:** StudyLoop, a study planner for college students.
- **What it does:**
  1. Turns a course syllabus into a week-by-week study schedule.
  2. Runs focus sessions with a built-in timer.
  3. Sends reminders before exams and deadlines.
- **Key benefit:** Students stop cramming because their study time is spread across the semester automatically.
- **Platforms:** iOS, Android, and web. There is **no desktop app**.
- **Price:** Free plan (up to 3 courses). **StudyLoop Plus** is **$4.99/month** (unlimited courses + calendar sync with Google Calendar).
- **Launch date:** January 12, 2027 (start of spring semester).
- **Website:** studyloop.example.com
- **StudyLoop does NOT include** AI tutoring, homework answers, or grade tracking.

### Do not invent
- No features, prices, discounts, trials, launch promos, dates, user numbers, statistics, testimonials, quotes, partner schools, or awards.
- Do not say StudyLoop is "AI-powered" or describe *how* it reads a syllabus (no "snap a photo," "upload a PDF," etc.).
- Do not name a reminder channel or timing (no "push notification," "email," "text," "24 hours before"). Just say it sends reminders before exams and deadlines.
- Calendar sync is **Google Calendar only** and **Plus only**. Do not mention Apple Calendar, Outlook, or calendar sync on the free plan.
- Do not promise better grades or outcomes. The stated benefit is spreading study time out so students stop cramming.
- If you mention what StudyLoop doesn't do, use the fact sheet wording (no AI tutoring, homework answers, or grade tracking). This is optional.
- Use the product name exactly: **StudyLoop** (capital S, capital L, one word) and **StudyLoop Plus**.

### Coordinator clarification (added after review round 2)
To keep review rounds converging, this is the standard for "invented":
- **Not allowed:** any product claim beyond the fact sheet (setup effort or steps, workflows such as "blocks," availability timing beyond the launch date, outcomes such as less stress or better grades), and specific made-up scenarios, numbers, or timelines (e.g. "weeks two through six," "an exam three days away").
- **Allowed:** general, non-specific framing of the cramming problem that any college student would recognize, and restating the stated benefit in plain words (e.g. "spread your study time across the semester so you stop cramming").
- When in doubt, use the fact sheet's own wording.

## Audience
- **Primary:** US college students, ages 18â€“24.
- **Secondary:** academic advisors (the LinkedIn snippet is for them).

## Tone
Friendly, upbeat, and practical. Talk like a helpful upperclassman, not a marketer.
- **Banned hype words:** revolutionary, game-changing/game changer, disruptive, groundbreaking, cutting-edge, next-level, unleash, supercharge, ultimate. Don't use stand-ins for these either.

## Core Message (keep consistent across all pieces)
**Syllabus â†’ Schedule â†’ Focus sessions â†’ Reminders â†’ Ready for exams.** StudyLoop spreads your study time across the semester so you stop cramming.
The Designer's diagram uses these exact five step names. Describe the product in that order in the blog post.

## Deliverables

### 1. `output/blog_post.md`
- **Length:** 550â€“650 words, not counting the H1 title. Headings below the H1 count toward the total.
- **Structure:**
  - One H1 title.
  - A hook of 2â€“3 sentences right after the title (no heading above it).
  - **At least 3 H2 sections.** Suggested: the cramming problem â†’ how StudyLoop works (syllabus â†’ schedule â†’ focus sessions â†’ reminders) â†’ platforms and pricing. You may add more.
  - The platforms (iOS, Android, web), both plans with the correct price, and the launch date (January 12, 2027) must all appear.
  - A closing call to action that points readers to **studyloop.example.com**.
- Markdown only: headings, paragraphs, lists, bold/italics. No images, embeds, or HTML.

### 2. `output/social_snippets.md`
Three snippets, each under its own heading, exactly these headings:
1. `## X/Twitter #1`: launch announcement. **Under 280 characters**, including 1â€“2 hashtags. Mention the launch date and the website.
2. `## X/Twitter #2`: highlight **one** specific feature (e.g. syllabus-to-schedule, focus timer, or reminders). **Under 280 characters**, including 1â€“2 hashtags.
3. `## LinkedIn`: **80â€“150 words**, aimed at **academic advisors** (e.g. a tool they can recommend to students who cram). Professional but warm. **At most 3 hashtags.** **End with a question.**

After each snippet, add a line in this form: `*Character count: N*` (X) or `*Word count: N*` (LinkedIn). Counts include hashtags and the website. Count with a script (e.g. Python `len()` for characters, whitespace-split for words), not by eye. For LinkedIn, the count includes the hashtags, and the closing question must be the last sentence (hashtags may follow it on their own line).

## Handoff (`.ai/handoff/writer.md`)
Include:
- The files you created.
- The blog post word count (excluding title) and each snippet's count, and how you counted.
- A **fact-check table**: every factual claim you made (feature, price, platform, date, website) mapped to the fact sheet line that supports it.
- Any notes for the Reviewer.

## Acceptance Criteria
- [ ] `output/blog_post.md` is 550â€“650 words (excluding the title) with an H1, a 2â€“3 sentence hook, â‰¥3 H2 sections, and a closing CTA to studyloop.example.com.
- [ ] `output/social_snippets.md` has all three snippets with correct headings, limits, hashtag counts, and stated counts that match the actual counts.
- [ ] The LinkedIn snippet targets academic advisors and ends with a question.
- [ ] Every fact matches the fact sheet. Nothing is invented. No banned hype words.
- [ ] Product name, prices, platforms, launch date, and website are identical everywhere.
- [ ] No grammar or spelling errors.
- [ ] `.ai/handoff/writer.md` is complete as described above.
- [ ] This file's status is `in_progress` when you start and `done` when you finish.




