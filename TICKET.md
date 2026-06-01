# Run Your Job Search With a Mentor and Family

## Objective

Upgrade your solo AI-driven job search into a small team operation. Set up a shared student repo with your mentor, migrate all the Skills from the previous lessons, build a structured `profile/` directory of source material, and configure Google Doc + Google Sheet for shared editing and tracking. Then (optionally) onboard a family helper to take the mechanical application + outreach grunt work off your plate, freeing you to focus on interview prep and project depth.

Read the tutorial: [Run This Job Search System With a Mentor and Family](https://github.com/easyscale-academy/learn_systematic_job_search-project/tree/04-Mentor-And-Family-Collaboration/)

## Actionable Items

**Part 1 — Walk the workflow with your mentor (required):**

1. **Create your student repo** — A brand new GitHub repo named `YYYY-MM-DD-[your-name]-job-search`. Add your mentor as a Collaborator with Write access.
2. **Migrate the Skills** — Create `.claude/skills/` and copy in 12 Skills: 7 from `learn_build_resume` (`summary-writer`, `summary-reviewer`, `bullet-writer`, `bullet-reviewer`, `deepen-gap-analysis`, `deepen-learning`, `deepen-interview`) and 5 from this course (`gen-job-search-prompt`, `gen-contact-finder-prompt`, `gen-outreach-message`, `job-query`, `job-company`).
3. **Build the profile/ directory** — Create `profile/resume/`, `profile/experiences/`, and `projects/`. Put at least one role-specific resume in `resume/` and at least one full case write-up in `experiences/`.
4. **Draft v1 of your resume using YOUR preferred template** — Use `summary-writer` and `bullet-writer` to draft content; arrange it in whatever resume structure / template you like. Run it through `summary-reviewer` and `bullet-reviewer` to fix what AI can catch.
5. **Notify your mentor for review** — Message your mentor: "v1 is ready, please review. The structure / template is what I'm comfortable with; I'd like your input on content." Your mentor should focus on content (bullets, Summary, narrative), with at most light formatting suggestions. They should NOT force you to adopt their own template / visual design.
6. **Iterate the resume with your mentor** — Accept their edits in GitHub, then paste into the Google Doc for formatting, export final PDFs (resume-1 / 2 / 3).
7. **Set up the platform matrix** — Register 1 LinkedIn account (your main direction) and 3 accounts each on 2+ other platforms (Indeed / Monster / ZipRecruiter / Dice, your call). Upload the matching role PDF to each.
8. **Set up the Google Sheet** — Suggested 2 tabs: `applications` (19-column header from tool 1 + `投递所用简历` column) and `contacts` (12-column header from tool 2 + `outreach_message` column).
9. **Run one full weekly cycle yourself** — Monday morning: run `/gen-job-search-prompt`, `/gen-contact-finder-prompt`, `/gen-outreach-message`. Monday evening / Tuesday: **you personally execute** the applications and outreach for at least 5 jobs + 5 contacts. You must do this yourself at least once before involving a helper, so you actually know the workflow.

**Part 2 — Onboard a family helper (optional, do this only if you want help with the mechanical work):**

10. **Set up account access** — Decide whether to share one Google account or have the helper register their own Gmail. Get the helper's browser logged into your Google + LinkedIn (you must be present for the first-time verification code).
11. **Bookmark the links** — Add the Google Sheet and Google Doc as bookmarks in the helper's browser.
12. **Write `parent-guide.md`** — A short ops guide in your student repo covering: form-field cheat sheet, PDF cheat sheet, "if stuck, skip" rule, and your specific answers for sponsorship / work authorization.
13. **Hold a 30-minute hands-on meeting with the helper** — Sit with them and walk through one real application + one real outreach. The helper does the actions, you observe. Record / screenshot the steps on their phone for their later reference.
14. **Run one full weekly cycle WITH the helper** — Following Monday, kick off the AI batch yourself, then hand the executable list to the helper. Confirm they completed it correctly (right PDFs, Sheet updated). Course-correct any mistakes immediately.

**Estimated time:** Part 1 setup: 4-6 hours one-time. Part 2 setup: 1-2 hours one-time (plus the 30-min meeting). Weekly cadence after that: ~30 min for student on Monday (kick off AI + spot-check) + 2-3 hrs for the helper.

## Checklist

**Part 1 (required):**

- [ ] **Student repo created** — A GitHub repo named `YYYY-MM-DD-[name]-job-search` exists, with your mentor added as a Collaborator with Write access
- [ ] **12 Skills migrated** — All 12 Skill folders are present under `.claude/skills/` in your student repo
- [ ] **profile/ structure built** — `profile/resume/` has at least one `role-*.md` file; `profile/experiences/` has at least one full case write-up; `projects/` exists (can be empty initially)
- [ ] **v1 resume drafted using YOUR template** — At least one role-specific resume file has full content (Summary + Experience bullets) in the structure / template of your own choosing
- [ ] **Mentor notified for review** — You explicitly messaged your mentor that v1 is ready and clarified the template / structure is your call; mentor's focus is content
- [ ] **Resume iterated in GitHub + finalized in Google Doc** — Mentor's edits are visible in commit history; at least one role's content has been pasted into Google Doc and exported as a PDF
- [ ] **Platform accounts registered** — At least 5 platform accounts exist (1 LinkedIn + 4 on other platforms), each with the matching role PDF uploaded
- [ ] **Google Sheet created** — Sheet named `[Your Name] - Job Tracker` exists, with at least `applications` and `contacts` tabs structured correctly
- [ ] **One full weekly cycle done SOLO** — You personally completed at least 5 applications + 5 outreach sends, with the Sheet updated to reflect them. (Not done by a helper — you have to do this once yourself first.)

**Part 2 (optional — only if you're bringing in a helper):**

- [ ] **Helper has account access** — Helper's browser can log into your Google account and LinkedIn without you being present
- [ ] **Bookmarks installed** — Helper's browser has the Sheet and Doc bookmarked
- [ ] **`parent-guide.md` written** — File exists in your student repo covering form fields, PDF mapping, and the "if stuck, skip" rule
- [ ] **30-min hands-on meeting held** — Helper has actually executed at least 1 application + 1 outreach with you watching; helper has reference screenshots / recording for later
- [ ] **One weekly cycle done WITH helper** — Helper completed their portion of one Monday batch; you verified the correct PDFs were uploaded and the Sheet was updated correctly

## Submission & Verification

This lesson is mostly about **building infrastructure that you'll run on for months**. Self-verify against the checklist above: if every Part 1 box is checked, you have a working solo system upgraded with mentor collaboration. If you also check Part 2, you have full team mode.

Keep the cadence going week after week — the actual job search results come from sustained execution, not from finishing this lesson once.

## Grading Rubric

> **For instructors and /teach-check assistant** — Students may skip this section.

- **Student repo exists and is named correctly:** Verify the repo follows `YYYY-MM-DD-[name]-job-search` and that you (the mentor) have Write access. If you don't have access, the student hasn't completed step 1.
- **All 12 Skills present:** Browse the student repo's `.claude/skills/` directory. All 12 named folders should be there.
- **profile/ structure is real, not a placeholder:** Open `profile/resume/role-*.md` and confirm there's actual resume content (not just headers). Open `profile/experiences/` and confirm at least one case write-up is substantive (multi-paragraph, with project context, technical detail, results).
- **Student drove the template, not the mentor:** Look at the resume's structure / visual style — it should reflect the student's preference. As the mentor, your edits should be visible in commit history as **content changes** (bullet wording, Summary positioning), not as **structural rewrites** of the template. If the student is using your template against their will, you've failed the spirit of this lesson.
- **Google Sheet is real with real applications:** Open the Sheet. The `applications` tab should have at least 5 real applied rows with dates and the matching resume number. The `contacts` tab should have at least 5 real contacts with outreach messages filled in.
- **Solo cycle completed before helper handoff:** Check the Sheet's earliest "Applied" entries — they should be the student's own work (timestamps consistent with the student working solo). Helper-driven entries should only show up after the student's own first cycle.
- **(If Part 2 done) Helper is actually executing:** Look for a pattern of bulk applications / outreach sends happening on a regular weekly cadence after the helper was onboarded. Spot-check that the resume PDFs match the resume number flagged in the Sheet (right PDF for the right job).
