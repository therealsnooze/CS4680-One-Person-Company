# Writer Handoff

## Files created
- `output/blog_post.md`
- `output/social_snippets.md`

## Counts
- Blog post: 582 words excluding the H1 title (`tail -n +2 | wc -w`; whitespace-split, so markdown tokens like list numbers and arrows count as words; still within 550-650 either way).
- X/Twitter #1: 198 characters (Python `len()`), 2 hashtags.
- X/Twitter #2: 157 characters (Python `len()`), 2 hashtags.
- LinkedIn: 123 words (whitespace-split, includes hashtags), 3 hashtags, ends with a question followed by the hashtag line.

## Fact-check table
| Claim | Fact sheet support |
|---|---|
| StudyLoop is a study planner for college students | Product |
| Turns a syllabus into a week-by-week study schedule | What it does #1 |
| Focus sessions with a built-in timer | What it does #2 |
| Reminders before exams and deadlines (no channel/timing given) | What it does #3 |
| Spreads study time across the semester so students stop cramming | Key benefit |
| iOS, Android, web; no desktop app | Platforms |
| Free plan, up to 3 courses | Price |
| StudyLoop Plus $4.99/month, unlimited courses + Google Calendar sync | Price |
| Launches January 12, 2027, start of spring semester | Launch date |
| studyloop.example.com | Website |
| No AI tutoring, homework answers, or grade tracking | "does NOT include" |

## Notes for the Reviewer
- Blog "Ready for exams" step is described only as a result of spread-out study time, with no outcome or grade promise.
- The blog's "get going" tips (gather syllabi, pick courses, run a focus session) are suggestions, not product claims.
- Blog uses the five step names in the required order: Syllabus, Schedule, Focus sessions, Reminders, Ready for exams.

## Round 2 changes
Addressed every item in `.ai/reviews/writer_review_r1.md`:
- Removed "don't have to rebuild your plan" / "remember every deadline" promises.
- Removed assignment/exam timing claims and "best time to start"; now only says the January 12 launch is spring semester and you can start planning from the first day.
- Replaced "what to study and when", "small and steady", "nothing sneaks up on you", and "exam week feels less like an emergency" with fact-sheet wording (week-by-week schedule; spread study time so you stop cramming).
- Removed unsupported extras: "phone between classes / library", "free plan covers the basics", "good fit for toughest classes".
- Snippets: X #1 "Free on iOS..." now "On iOS, Android, and web, with a free plan"; X #2 "you always know what's coming" removed. LinkedIn unchanged.
- Added a few fact-safe sentences to keep the length in range.

## Updated counts (script)
- Blog post: 586 words excluding H1 (whitespace split of lines after the H1); 582 if arrows and list numbers are not counted.
- X/Twitter #1: 211 characters, 2 hashtags.
- X/Twitter #2: 138 characters, 2 hashtags.
- LinkedIn: 123 words, 3 hashtags, ends with a question then hashtag line.

## Updated fact-check table
| Claim | Fact sheet support |
|---|---|
| Study planner for college students | Product |
| Syllabus becomes a week-by-week study schedule | What it does #1 |
| Focus sessions with built-in timer | What it does #2 |
| Reminders before exams and deadlines | What it does #3 |
| Study time spread across semester; stop cramming | Key benefit |
| iOS, Android, web; no desktop app | Platforms |
| Free plan, up to 3 courses | Price |
| StudyLoop Plus $4.99/month, unlimited courses + Google Calendar sync | Price |
| Launch January 12, 2027, start of spring semester | Launch date |
| studyloop.example.com | Website |
| No AI tutoring, homework answers, or grade tracking | Does NOT include |

## Round 3 changes
Addressed `.ai/reviews/writer_review_r2.md` and the Coordinator clarification:
- Cramming problem rewritten in general terms; removed "weeks two through six", "exam three days away", and "whole unit in one night".
- Removed "work through one block at a time", the "only takes a few steps" line, the getting-started bullet list, and "start planning from the first day". The launch section now says only that January 12 is the start of spring semester.
- Replaced "leave cramming behind" and "steady study time instead of last-minute panic" with the fact sheet's benefit wording (spreads your study time across the semester so you stop cramming).
- Removed "You don't have to become a planning expert", "a simple way to try", and "head into exams with study time done".
- X/Twitter #2 now opens with the reminders fact; "Exams and deadlines sneak up fast" removed.
- Added only restatements of existing facts to keep the length in range.

## Round 3 counts (script, these supersede earlier counts)
- Blog post: 583 words excluding H1 (whitespace split of lines after the H1); 578 not counting arrows and list numbers.
- X/Twitter #1: 211 characters (unchanged), 2 hashtags.
- X/Twitter #2: 103 characters, 2 hashtags.
- LinkedIn: 123 words (unchanged), 3 hashtags, ends with a question then the hashtag line.
- The counts in `output/social_snippets.md` match these.

The fact-check table above is unchanged; no new claims were added.

## Round 4 changes
- "What StudyLoop Doesn't Do": removed the sentence about answers/tracking grades; the section now uses only the fact-sheet wording (does not include AI tutoring, homework answers, or grade tracking).
- Removed "You'll find the product and its two plans there"; the CTA now just directs readers to studyloop.example.com.
- Nothing else changed. Snippets are unchanged (X #1: 211 characters, X #2: 103 characters, LinkedIn: 123 words).

## Round 4 count (canonical, supersedes earlier blog counts)
- Blog post: **560 words** excluding the H1.
- Method: Python, read `output/blog_post.md` as UTF-8, drop the first (H1) line, `len(text.split())`. Arrows and markdown symbols count as tokens.
