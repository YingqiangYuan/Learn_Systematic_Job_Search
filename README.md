# Run This Job Search System With a Mentor and Family

> The previous lesson taught you **how to run the AI job search system solo**: three Skills to generate prompts, find contacts, and batch-write cold messages, all tracked in a Google Sheet. This lesson upgrades that workflow into **team mode** — bring in a mentor to sharpen your resume content, bring in a parent (or any willing helper) to take the mechanical application grunt work off your plate. Same toolset, more hands on it, much higher output and quality.

---

## Why This Lesson Is Worth Your Time

Job hunting is **both knowledge work and grunt work**:

- **Knowledge work**: deciding how to position your resume, polishing each bullet, reading JDs carefully, choosing the right outreach angle — these require *your* judgment and nobody can do them for you.
- **Grunt work**: clicking each LinkedIn link, uploading the right PDF, filling the same form fields (school name, graduation date, phone, address, sponsorship Y/N) for the hundredth time, hitting Submit — repetitive, time-consuming, and requires zero thought.

After the previous lesson, you can 10x the knowledge-work side with AI. But most students still get stuck for two reasons:

1. **You can edit your own resume forever and it'll still feel "fine to me"** — you need an outside reader who knows the industry to be your mirror. That's the mentor's role.
2. **30-50 applications + 20-30 outreach messages a week is enough physical labor to break your will** — you need someone else to handle the "click, upload, fill, submit" loop. That's where a parent (or a roommate, or any trusted helper) fits in.

This lesson solves both. By the end, you stop fighting solo and run as a **small job-search team**: you own everything that requires judgment, your mentor sharpens your content to a level you can't reach alone, and your helper multiplies your throughput. Three people, three clear roles, output goes up exponentially.

> **Prerequisite**: you must have completed the previous lesson (Branch 03) and be able to run the full solo workflow on your own. If you've never run it yourself, you won't know what to delegate to the mentor or your helper — bringing them in too early just creates confusion.

---

## The Lesson Has Two Parts

- **Part 1: Student + Mentor collaboration** — how to set up a shared student repo so the mentor can edit your resume directly, how to use Google Docs for formatting, how to track everything in a Google Sheet.
- **Part 2: Student + Family collaboration** — what tasks are safe to hand to a family helper, what tasks you must *never* delegate, how to set up account access, and the weekly cadence that makes it all run.

The two parts are independent. You can do just Part 1 (no helper) or just Part 2 (no mentor), but **the full design is both**. Aim for both if you can.

---

# Part 1: Student + Mentor Collaboration

## 1.1 Create a Student Repo (your shared workspace with the mentor)

You need a GitHub repo dedicated to your job search. **Not a fork of this course's repo** — a brand new repo that's *yours*.

**Naming convention**: `YYYY-MM-DD-[your-name]-job-search`

Example: `2026-05-31-alex-chen-job-search`

Why the date? Because that's the **official start date** of your systematic job search. Six months from now, you'll glance at the repo and instantly know "right, that's when I got serious." This repo will accumulate new artifacts over time (new portfolio pieces, new resume versions, new experience write-ups) — it's the central hub of your entire job search journey.

**Permissions**: in the repo settings, add your **mentor as a Collaborator with Write access**. They'll be able to edit your resume files directly (like reviewing code), and you'll see every change with commit history showing what was changed and why.

> **Why not work directly inside this course's repo?** Because this course's repo is teaching material — it has someone else's (the instructor's) artifacts in it. Your student repo is *your asset*: everything in it is about you. Mixing the two gets messy fast, and your mentor won't know what's a teaching example vs. your actual resume.

---

## 1.2 Migrate the Skills (bring the tools into your workspace)

A brand new student repo is empty. You need to copy **all the Agent Skills** from the previous courses into it — otherwise none of the `/gen-job-search-prompt`-style commands will work inside your new repo.

**Step 1**: in your student repo root, create the folder `.claude/skills/`

**Step 2**: from the **previous course `learn_build_resume`**'s `.claude/skills/`, copy these 7 folders:

- `summary-writer` — interactive resume Summary drafting
- `summary-reviewer` — harsh interviewer-style critique of your Summary
- `bullet-writer` — write experience bullets (Job Family universal version)
- `bullet-reviewer` — fine-tune bullets for a specific JD
- `deepen-gap-analysis` — honest audit of whether your bullets survive follow-up questions
- `deepen-learning` — thought experiments to fill in what you don't actually know
- `deepen-interview` — mock interview to test what you've learned

**Step 3**: from **this course `learn_systematic_job_search`**'s `.claude/skills/`, copy these 5 folders:

- `gen-job-search-prompt` — generates the LinkedIn job-search prompt
- `gen-contact-finder-prompt` — generates the LinkedIn contact-finder prompt
- `gen-outreach-message` — batch-writes cold messages
- `job-query` — cross-platform search strategy (LinkedIn / Indeed / Glassdoor)
- `job-company` — web search for target companies' career pages

After migrating, your student repo should look like this:

```
2026-05-31-alex-chen-job-search/
└── .claude/
    └── skills/
        ├── summary-writer/
        ├── summary-reviewer/
        ├── bullet-writer/
        ├── bullet-reviewer/
        ├── deepen-gap-analysis/
        ├── deepen-learning/
        ├── deepen-interview/
        ├── gen-job-search-prompt/
        ├── gen-contact-finder-prompt/
        ├── gen-outreach-message/
        ├── job-query/
        └── job-company/
```

All 12 Skills now live in your own repo — **this is your private AI job-search toolbox**. Any time you open Claude Code in this repo, every `/` command is available.

> **Why copy instead of reference?** Because over time you'll **tweak these Skills for your specific situation** — adjust the default target-company list, shift the outreach tone preference, etc. Editing Skills in your own repo affects nobody. Editing them in the original course repo conflicts with the original author's version.

---

## 1.3 Configure the `profile/` directory (raw material for your mentor)

Whether your mentor can give you real feedback isn't about how good they are — it's about **whether you've given them enough raw material**. If all you hand them is a single resume PDF, all they can do is tweak punctuation. They can't make substantive improvements.

So your student repo needs a **structured profile directory** holding all your source material:

```
2026-05-31-alex-chen-job-search/
├── profile/
│   ├── resume/
│   │   ├── role-1-data-science.md       # Data Science resume version
│   │   ├── role-2-ai-engineer.md        # AI Engineer resume version
│   │   └── role-3-backend.md            # Backend resume version
│   ├── experiences/
│   │   ├── 2025-06-15-experience-1-rag-customer-support-agent.md
│   │   ├── 2024-09-01-experience-2-stripe-payments-internship.md
│   │   └── 2024-03-20-experience-3-airbnb-clone-capstone.md
│   └── objective.md
└── projects/
    ├── project-1-multimodal-search-engine/
    │   ├── design.md
    │   ├── architecture.md
    │   └── timeline.md
    └── project-2-ai-tutor-platform/
        └── design.md
```

**What each folder is for:**

- **`profile/resume/`** — **one file per target role**. You won't apply to a single direction; you might target Data Science, AI Engineer, and Backend in parallel. The three resume versions mostly differ in the Summary (positioning) — bullets are largely shared. One file per role tells your mentor exactly which direction this version is aimed at.

- **`profile/experiences/`** — **the full case write-up for each experience that appears on your resume**. Your resume can fit only 3-4 bullets per experience (space is tight), but the full story might run 5 pages: project context, technical choices, what went wrong, quantified outcomes. The **complete material** lives in `experiences/`. Filenames use the format `YYYY-MM-DD-experience-N-title.md` (date is roughly when the experience happened).
  - These case files are also the natural output of the previous course's `deepen` Skills — projects you've stress-tested with `/deepen-gap-analysis` end up as case docs that live here.

- **`projects/`** — **projects you haven't built yet, but will**. If your mentor designs a new portfolio piece for you (e.g., "build a multimodal search engine to round out your portfolio"), the design docs go here. Once built, you write up the full case in `experiences/` and add bullets to your resumes.

**Why three layers?** Because they map to three states:
- `projects/` = **future tense** (planned or in-progress)
- `experiences/` = **present-perfect tense** (done, can talk about in depth)
- `resume/` = **polished version** (bullets extracted from `experiences/`, assembled by role)

When your mentor reviews your resume, they open `resume/role-1-data-science.md`, spot a weak bullet, jump over to the matching `experiences/2025-06-15-rag-customer-support-agent.md` for the full story, then come back and rewrite the bullet. **The whole flow stays in one repo** — they don't have to ping you asking "what else did you do on that project?"

---

## 1.4 Google Docs for Formatting (content in GitHub, presentation in Docs)

GitHub is where you edit **content**. Google Docs is where you tune **presentation**. Clean split:

- **GitHub (your student repo)**: text content, bullet wording, Summary wording — iterated here with your mentor
- **Google Docs**: font, size, line spacing, PDF export — tuned here into a final polished PDF

### Doc structure

Ask your mentor to **create a Google Doc** for you (they create it, then share it to your Gmail). Name it: `[Your Name] - Resume`.

Inside the Doc, **each Tab is one role's resume** (Google Docs supports left-side tab navigation):

- Tab 1: Data Science resume
- Tab 2: AI Engineer resume
- Tab 3: Backend resume

After you finish editing `role-1-data-science.md` in GitHub, you **copy-paste the content into Doc Tab 1**, adjust font sizing, line spacing, right-align dates, and export as PDF.

### The fine art of bullet length

This sounds trivial but it's actually critical: **bullet length directly drives the "density feel" and readability of your resume**.

Once your bullet lands in Google Docs, it takes up 1, 2, or 3 lines. Rules:

- **Ideal**: 2 lines (information-dense without crowding)
- **Acceptable**: 1 line (clean and snappy — good for "overview" bullets)
- **Use sparingly**: 3 lines (only when the bullet is exceptional, e.g., has a jaw-dropping number)
- **Must avoid**: 1 line plus a few extra words (a bullet that runs 1.2 lines, with 3 lonely words orphaned on line 2 — looks ugly, wastes space, screams "not actually edited")

**Workflow**: write the bullet in GitHub → paste into Google Docs → check the line count → if you see the "orphaned words" pattern, go back to GitHub and trim words to land on exactly 1 line, OR add detail to fill exactly 2 lines. Iterate.

### Bullets aren't a feature dump — they tell a career narrative

The biggest mistake when writing bullets is **mindless feature-listing**: "I did A, used B, implemented C, handled D...". The reader walks away remembering a pile of nouns and has no idea what kind of engineer you actually are.

Correct approach — **each experience gets 3-4 bullets that tell a complete story**:

- **Bullet 1 (the overview bullet)**: skip the details, lead with **what you built / what problem it solved / what kind of project it was**. Even a non-technical HR reader should get it instantly — "ah, this person built X, neat."
- **Bullets 2-4 (the deep-dive bullets)**: each one highlights one strength. Pick from: your **contribution** (what slice of the team's work was yours) / your **technical depth** (the hard stuff you used) / your **innovation** (something non-standard you designed) / your **results** (quantified business impact).

Example (**note: this is just one AI-track student's resume used for illustration** — the same approach works for any track: data, backend, frontend, product, etc. Every student's three target roles are different, and **you and your mentor should align on which roles to target early on**, because your mentor will plan your future projects to match those target roles). Suppose your project is "built a RAG agent to handle customer-support tickets":

```
Bullet 1 (overview): Built a RAG-based customer service agent that handles 60%
                     of L1 tickets autonomously, deployed to production for a
                     SaaS team of 200K users.

Bullet 2 (tech):     Designed a hybrid retrieval pipeline combining BM25 +
                     dense embeddings with a re-ranker, achieving 0.89 NDCG@10
                     on the internal eval set.

Bullet 3 (novelty):  Implemented a hallucination guardrail using LLM-as-judge
                     with structured output, reducing wrong answers from 12%
                     to 1.5%.

Bullet 4 (result):   Cut average ticket resolution time from 45 min to 8 min,
                     saving an estimated $180K/year in support headcount.
```

HR reads Bullet 1 and gets the gist. Hiring Manager reads Bullets 2-3 and sees real technical chops. Director reads Bullet 4 and sees business impact. **One bullet per reader role** — everyone walks away with something they care about.

### Review flow

1. You use `summary-writer` and `bullet-writer` to draft v1 of the resume content (in GitHub)
2. Run it through `summary-reviewer` and `bullet-reviewer` for an AI critique, fix what you can
3. Make sure `profile/experiences/` and `projects/` are filled out with **complete raw material** — this step is critical, without source material your mentor has nothing to work with
4. Notify your mentor: **"I've gone as far as I can on my own. Please review."** Mention that you've already filled the resume in using your own preferred structure / template — your mentor will focus on **content**, not on imposing their own template choice on you.
5. Mentor edits directly in GitHub (like a code review, you see commit diffs)
6. You accept the mentor's edits, then paste into Google Docs for formatting, export PDF
7. **The resume is never "done"** — every time you complete a new project, come back to the student repo, add a new `experiences/` doc, then update the relevant resume versions. Loop forever.

> **About the template / design split**: a good mentor reviews **content** (does this bullet tell a story, is this Summary positioned correctly, is the impact quantified). They might make small formatting suggestions ("move dates to the right margin"), but they should *not* force you to use their preferred template or visual design. Your resume is yours — your name on it, your aesthetic, your call. Bring your own template; the mentor reviews what's *in* the template.

---

## 1.5 Multi-Platform Matrix (7+ shots on goal with one resume set)

Resume polished? Next step: **get it in front of as many recruiters as possible**. Only posting to LinkedIn leaves a lot of opportunity on the table.

### Export three PDFs

For your three target roles, export three PDFs:

- `resume-1-data-science.pdf`
- `resume-2-ai-engineer.pdf`
- `resume-3-backend.pdf`

### Platform matrix

The main job platforms for tech / AI roles in the US:

- **LinkedIn** (mandatory) — where most recruiters look
- **Indeed** (mandatory) — huge volume, many companies post only here
- **Monster** (recommended) — legacy platform, still strong in certain industries
- Optional adds: ZipRecruiter, Dice (technical roles), Glassdoor, Wellfound (startups). **You can find more vertical-specific platforms too** — the more entry points the better.

### Account allocation rules

**LinkedIn is the exception**: it has a **hard rule — one real person, one profile**. So you'll have a single LinkedIn account, and that profile carries your **strongest direction** (whichever of the 3 roles you most want). When applying via LinkedIn, you use the matching resume PDF.

**Every other platform (Indeed / Monster / ZipRecruiter / Dice / etc.) can be matrixed** — three accounts per platform, each with a different role's resume. The logic is simple: your three resumes all represent you, just facing different directions. Giving each direction its own account means **recruiters searching by direction find a focused match**, instead of digging through one resume that tries to be three things at once.

How to register them:
- Set up 3 separate email addresses (Gmail is easy)
- Register one account per platform with each email
- Upload one role-specific PDF per account

**About the name field**:

The simplest path — **use your real name on all three accounts**. No platform rule forbids this. The system sees different emails + different direction signals; it doesn't run "is this the same person?" inference.

If you're feeling slightly paranoid about platforms possibly merging same-name accounts, **use light name variants**:
- Account 1: full legal name (`Alex Chen`)
- Account 2: middle initial added (`Alex M. Chen`)
- Account 3: nickname or alternate form (`Al Chen`)

Variants are slightly safer. **Recruiters reach out to invite you to interview regardless of which variant you used; the legal name only matters at offer / onboarding**, where you submit your actual legal name. Any of the above is fully compliant. Resume content is real, nothing fabricated.

### Your application matrix

Assuming you start with just LinkedIn + Indeed + Monster (3 platforms), you end up with **7 "platform + resume" combinations**:

1. LinkedIn + resume-1 (your main direction)
2. Indeed account 1 + resume-1
3. Indeed account 2 + resume-2
4. Indeed account 3 + resume-3
5. Monster account 1 + resume-1
6. Monster account 2 + resume-2
7. Monster account 3 + resume-3

If you add ZipRecruiter / Dice / other platforms, the count keeps growing — 10, 15, more. **More entry points means the same job might surface to you through multiple channels**, and recruiters see you across multiple pools.

> **Cost of the multi-account approach**: you're managing 5-6 email addresses + 5-6 passwords. Use 1Password or your browser's password manager. Each account takes ~30 minutes to set up (school, skills, work history). One-time investment, pays back forever.

---

## 1.6 Google Sheet Tracking (the dashboard your mentor can see)

Having your mentor review your resume is one thing. Having your mentor **see what you're applying to, how many, and who's responded** is another. That's what the Google Sheet is for.

### Sheet structure

Ask your mentor to **create a Google Sheet** for you (same as the Doc — they create it, share to your Gmail with Edit permission). Name it: `[Your Name] - Job Tracker`.

**Suggested structure (adapt to your own habits)** — two tabs is enough to start:

- **Tab `applications`** — every job you've applied to
- **Tab `contacts`** — every contact you've found, with a final column holding the outreach message itself (no need for a separate `outreach` tab — keeping person and message on the same row makes execution easiest, since whoever's actually sending sees the person and their copy together)

If you later take the content marketing lesson, add a `content` tab. Want to track interview pipeline? Add an `interviews` tab. **How you organize the sheet is your call** — the templates from earlier lessons are suggestions, not rules.

### How to fill each tab

**applications tab** — 19-column Chinese header (carries over exactly from the previous lesson's tool 1 TSV), plus one extra column called `投递所用简历` (resume used) marking whether you used resume-1, 2, or 3.

Two ways to populate it:
- Use `/gen-job-search-prompt` with a specific resume (matching a role), run it on LinkedIn, **paste the full 19-column TSV** into the applications tab. Mark "resume-1" in the resume column.
- Use `/job-company` to find company career pages manually, pick jobs to apply for, and **append them by hand** to the applications tab.

**contacts tab** — 12-column English header (matches the previous lesson's tool 2 TSV), plus one extra column `outreach_message` for the generated copy.

How to populate:
- For jobs you've applied to that you're **especially excited about**, run `/gen-contact-finder-prompt` to find 5-15 contacts. Paste the TSV into the contacts tab.
- Run `/gen-outreach-message` to batch-generate messages for everyone, then **paste each person's message into their row's `outreach_message` column**.

If you have a **portfolio site**, the message includes the link. If you don't, just send without — add it later once your portfolio is up.

### The weekly cadence (the core of the whole system)

Job hunting runs on a fixed schedule: **every Monday**. Once a week is enough.

**Monday — AI does the heavy lifting (you press a few keys and walk away)**

1. `/gen-job-search-prompt` with a specific resume → Claude for Chrome runs it on LinkedIn → target **30-50 jobs per week** → TSV goes into the applications tab
2. From those 30-50, **pick the few companies you most want to interview at** (5-10 of them) and run `/gen-contact-finder-prompt` against *those* → contacts tab. **Not every job needs contacts** — for ordinary applications, Easy Apply is fine. Reserve the outreach effort for the jobs you genuinely want to break into.
3. `/gen-outreach-message` to batch-generate messages for the curated contacts → copy each message into the `outreach_message` column in contacts tab

The hands-on time across these three steps is short — **after you kick them off, Claude / Chrome is doing the work** while you're free to attend class, do LeetCode, or build your portfolio project. Come back later and collect the results. **You can also kick this off before bed** — wake up and the TSVs are sitting there.

**Monday evening / Tuesday — execute applications + send outreach** (this is the part your family helper takes over, covered in Part 2 below)

> **About Claude Code token usage**: `/gen-job-search-prompt` and `/gen-contact-finder-prompt` have the AI clicking around LinkedIn and reading JDs, **which burns through tokens**. If you're on Claude Pro ($17/mo) and hitting the cap, you can **upgrade to Max ($100/mo)** (much higher ceiling), or **register a second account dedicated to this**. Running once or twice a week, Pro is probably fine — upgrade only when you actually need to.

A steady 30-50 applications + 5-10 high-quality contact outreaches per week, sustained for three months, is **400-600 jobs + 60-120 quality contacts**. Vastly better than spray-and-pray on thousands of postings — every application here was AI-filtered, every contact actually matches.

> **Future expansion**: once you take the content marketing lesson, your blog post log can live in the same Sheet as a `content` tab. **One Sheet manages everything related to job search** — your mentor opens one link and sees the whole picture.

---

## 1.7 Part 1 Summary

After finishing Part 1, you and your mentor should have:

1. ✅ A shared GitHub student repo (`YYYY-MM-DD-[your-name]-job-search`)
2. ✅ All 12 Agent Skills sitting under your repo's `.claude/skills/`
3. ✅ A complete `profile/resume/`, `profile/experiences/`, `projects/` structure
4. ✅ A Google Doc (multiple tabs, one resume per tab)
5. ✅ 3 exported PDFs (resume-1 / 2 / 3)
6. ✅ 5-7 platform accounts registered, profiles filled out
7. ✅ A Google Sheet (suggested: `applications` + `contacts` tabs, contacts ends with the outreach message column; expand as needed)

**Build this infrastructure once and you'll run on it for the next 6-12 months.** Job hunting is a long game — spending an extra day or two on setup saves you 100x that downstream.

---

# Part 2: Student + Family Collaboration

> **This part is written for both the student and the family helper.** Student reads it first to understand the workflow end to end, then **sits down with the helper for a meeting** and walks through it together. This section can also be printed or forwarded directly to the helper.

## 2.1 Why a Family Helper Makes Sense

AI has automated the "thinking" — finding jobs, writing outreach, filtering companies. **But the last mile is still manual**:

- Click the Easy Apply link on LinkedIn
- Upload the right resume PDF
- Fill in the form fields (school name, graduation year, sponsorship Y/N, work authorization, demographic questions...)
- Hit Submit

**Why can't a bot do this?** Because **most job platforms strongly discourage automated submission behavior** — once a platform detects an unusual pattern (e.g., 10 applications in a minute), the lightest consequence is account downranking (your resume sinks in search results), the heaviest is feature restriction or worse. The connections, profile, and outreach history you've worked so hard to accumulate could evaporate overnight. **Just not worth the risk.**

So the last mile **has to be a human**.

That human is, by default, you. But your day still has 24 hours and you also need to prep for interviews, work on projects, grind LeetCode, and handle classes. At 30-50 applications a week, averaging 5-10 minutes per application (Easy Apply: 2 min; company-site forms: up to 15 min), **just the submissions eat 5-8 hours**. That time is far better spent on things with real cognitive value — deepening a project, prepping for interviews, learning new tech.

**The helper's role is clear**: do the things AI can't do but that don't require domain judgment, so the student's time gets freed up for things that do.

---

## 2.2 What a Helper CAN Do, and What They Absolutely **Cannot** Do

This is the most important section. Student and helper both need to read it carefully.

### ✅ Things a helper CAN do

- **Open "not yet applied" job links from the Google Sheet** and follow them to LinkedIn / Indeed / Monster
- **Match the resume number (1 / 2 / 3) flagged in the Sheet to the correct PDF** and upload it (this is critical; see below)
- **Fill in routine form fields** (name, school, graduation year, phone, address, email)
- **Answer standardized questions** (work authorization Y/N, sponsorship Y/N — the student tells the helper upfront how to answer these for all jobs)
- **Hit Submit**
- **Return to the Sheet and mark "Applied"** with the date
- **Log into the student's LinkedIn and send connection requests + messages in order** using the script the student prepared

### ❌ Things a helper absolutely **CANNOT** do

**Tasks the student cannot delegate:**

- **❌ Apply to jobs the student hasn't read** — the student must read every JD personally and decide whether to apply. Why? Reading JDs is interview prep — if you can't get through a JD and don't even know what the company does, **how are you going to answer "tell me why you applied to us" or pick up JD-keyword references during the interview?** Outsourcing the search part means you walk into interviews blind. **This kind of shortcut always backfires.**
- **❌ Have the helper reply to messages** — when someone responds on LinkedIn, **only the student replies**. A helper without context on tech / the JD / the student's projects will reply in a way that immediately reads as "this isn't the same person," nuking all the prior outreach work and burning the contact. **Helper sends only, never replies. Replies belong to the student.**
- **❌ Anything requiring judgment** — "should we tweak the tone of this message?" "is this company worth applying to twice?" These involve judgment about the student's career direction. The helper can't help, and forcing it leads to errors.

Easy rule: **anything involving judgment, reading, replying, or thinking → student. Anything that's clicking, uploading, form-filling, copy-pasting → helper.**

---

## 2.3 Account Setup (giving the helper login access)

### Recommended approach: share one Google account

The simplest path is for **the helper and student to share the student's Google account** (this is also the email behind your LinkedIn / Indeed / Monster registrations).

Why? Because everything the helper does — opening the Sheet, opening the Doc, logging into LinkedIn — flows through the Google account. **One shared account = minimum friction**, and the helper doesn't have to remember a stack of passwords.

If sharing the full Google account isn't comfortable, have the helper **register their own Gmail**, and the student **shares the Sheet and Doc with that Gmail at Edit permission**. LinkedIn still requires the helper to log into the student's account (LinkedIn doesn't allow multiple profiles for one person).

### First-time login (student must be present)

The first time the helper logs into the student's Gmail or LinkedIn, the platform will **send a verification code to the student's phone**. This step has to happen with the **student present** — student reads the code off the phone, helper enters it.

After one successful first login, **the helper's computer / browser is remembered**, and subsequent logins won't trigger verification. So this is a one-time setup step.

### Bookmark the links

The student saves the two key links (Google Sheet, Google Doc) **to the helper's browser bookmarks bar**. The helper just clicks the bookmark to get in — no need to type URLs or remember anything.

### Reliable internet

The whole flow depends on the helper having reliable access to Google services and LinkedIn. If their network drops, the workflow stalls — so help them confirm their internet is dependable before starting the weekly cadence.

---

## 2.4 The Monday Cadence (student goes first, helper follows)

The whole rhythm is **every Monday**. Pick a day, make it routine.

### Monday — student kicks off the AI batch (hands-on time is short, then walk away)

The student uses the Skills from the previous lesson to kick off three things:

1. **Find new jobs** — `/gen-job-search-prompt` with Claude for Chrome, target **30-50 jobs for the week**, paste into the `applications` tab. Mark which resume (1 / 2 / 3) each row uses.
2. **Find contacts** — from those 30-50, **pick the 5-10 companies you most want to interview at**, run `/gen-contact-finder-prompt` against those (not every job needs contacts — for ordinary applications, Easy Apply is fine; outreach is reserved for the jobs you really want to break into). Paste results into the `contacts` tab.
3. **Generate outreach messages** — `/gen-outreach-message` batches them. **Paste each message into the matching contact's `outreach_message` column** (so the helper sees the person and copy on the same row, easiest to execute). If pasting is annoying, **just send the whole Markdown file to the helper directly** (Slack, email, text — any channel works).

The actual hands-on portion is **a few key presses + answering a couple of Skill questions**. The rest is Claude / Chrome running. Kick it off in the morning and go to class / LeetCode / project work, **or kick it off before bed** and collect TSVs at breakfast.

### Monday evening / Tuesday — helper's 2-3 hours

The helper opens the computer and works through the Sheet:

**Applications work:**
1. Open the `applications` tab, find all rows where "申请状态" (application status) is empty (= not yet applied)
2. Top to bottom, **one row at a time**, click the job link
3. **Check the `投递所用简历` (resume used) column carefully**: if it says resume-1, upload `resume-1-data-science.pdf`; if resume-2, upload `resume-2-ai-engineer.pdf`. **This step absolutely cannot be mixed up** — uploading the AI Engineer resume for a Data Science role gets passed on at first glance.
4. Fill the form, hit Submit
5. Back to the Sheet, mark "Applied" in 申请状态, today's date in 申请日期

**Outreach work:**
1. Open the `contacts` tab (or the Markdown file the student sent), work down the `outreach_message` column top to bottom
2. Log into the student's LinkedIn, send connection requests in order
3. When sending the connection request, **attach the matching message** (LinkedIn Connection Requests are limited to 300 chars; the student's messages are already under that, so just copy-paste)
4. After each send, **mark "Contacted" in that contact's `outreach_status` column** and today's date in `sent_date`

**Helper's core operating principle: follow the order, match the PDF number exactly, send the messages as written. No improvising. No additions or subtractions. No edits.**

---

## 2.5 The "Operations Guide" the Student Prepares for the Helper

The helper will be confused the first time. The student owes them a short ops guide.

Suggested: create a `parent-guide.md` in your student repo with:

### A. Standard form-field cheat sheet

The student writes down the "standard answers" for these fields ahead of time; the helper just copies them in:

- **First Name** — (your first name as it appears on your resume)
- **Last Name** — (your last name as it appears on your resume)
- **Email** — (your job-search email)
- **Phone** — (your phone number)
- **Address** — (your current address)
- **School Name** — (your school's full official name)
- **Graduation Date** — (your graduation month / year)
- **Are you authorized to work in the US?** — (your standard answer: Yes / No)
- **Will you require sponsorship now or in the future?** — (you **must** explicitly tell the helper how to answer — varies per student)
- **How did you hear about us?** — LinkedIn / Indeed (whichever platform they're on)
- **Race / Gender / Veteran Status** (demographic questions) — tell the helper whether to answer "Prefer not to say" or to fill it in honestly

If the helper isn't comfortable with English, the student should **annotate each field with a short note in the helper's language** and include screenshots showing "this field corresponds to *this* line in your resume PDF."

### B. Resume PDF cheat sheet

```
resume-1-data-science.pdf   → Data Science track. Applies to keywords: Data Scientist, ML Engineer, Analytics
resume-2-ai-engineer.pdf    → AI Engineer track. Applies to keywords: AI Engineer, GenAI, LLM, Applied AI
resume-3-backend.pdf        → Backend track. Applies to keywords: Backend Engineer, Software Engineer, Full-Stack
```

(In practice the helper just reads the `投递所用简历` column in the Sheet and doesn't need to make any judgment. This cheat sheet is a fallback for when the column was missed.)

### C. What to do when stuck

Tell the helper clearly: **if you don't know, skip it. Don't guess.**

How to skip: in the `备注` (notes) column of that Sheet row, write "stuck on field XX, student handle." Then move to the next row. Student batches up the stuck rows in the evening.

**Do NOT encourage guessing** — one wrong answer (e.g., misreporting sponsorship) can get the entire application auto-rejected.

### D. Hold a 30-minute meeting with the helper

A doc alone isn't enough. **The student must sit down with the helper for an actual meeting**:

1. Walk through **one real application together** (open the link → upload the PDF → fill the form → Submit → mark the Sheet), with the helper doing the actions and the student observing
2. Walk through **one real outreach together** (log into LinkedIn → find the contact → send connection request + message → mark the Sheet), with the helper doing the actions
3. Screen-record or photograph the two flows on the helper's own phone, so they can review later when memory fades
4. Answer every question the helper has

This meeting is **the single most important 30 minutes for whether the whole system actually runs**. Don't skip it because you're busy.

---

## 2.6 Part 2 Summary

After finishing Part 2:

1. ✅ You and your helper **share one Google account** (or the helper has their own Gmail with Edit permission on the Sheet/Doc)
2. ✅ The helper's computer can log into your LinkedIn / Indeed / Monster
3. ✅ The helper's browser has Sheet + Doc bookmarked
4. ✅ You wrote a `parent-guide.md` covering the common scenarios
5. ✅ You held a 30-minute meeting with the helper and walked through both flows hands-on
6. ✅ You both agreed on the weekly Monday rhythm (student kicks off AI in the morning → helper executes later)

The helper saves you 5-8 hours/week of grunt work, and you spend that time on **deepening projects / interview prep / learning new tech**. That's the concrete payoff.

---

## FAQ

### What if I don't have a mentor?

Just do Part 2 (family helper) on its own. The Part 1 student repo can still be set up — you just edit your resume solo, no mentor review. The lack of a mentor doesn't stop you from **accumulating raw material**. Whenever you do find a mentor later (or hire one), the repo is already there, just add them as a collaborator and you start the review loop immediately. **No need to rebuild any infrastructure.**

### What if my family is far away or not nearby?

Doesn't matter physically — the whole workflow is asynchronous. Student preps the jobs and messages Monday morning; helper executes whenever they have time that day or next. No face-to-face needed.

If family genuinely can't or won't help, **a roommate, a classmate, or a friend** works too. Same logic — anyone you trust to follow the workflow exactly can play the helper role.

### Privacy concerns about sharing a Google account?

If having the helper see all your Gmail / Google Photos feels uncomfortable, have them **register their own Gmail** and you share the Sheet and Doc with that account at Edit permission. LinkedIn unfortunately requires shared login — but everything on your LinkedIn **is already meant to be publicly visible for job search anyway**, so there isn't much privacy to lose there.

### What if the helper uploads the wrong resume?

Catch it early (same day) and you can **withdraw the application** — most platforms allow withdrawal within 24 hours (LinkedIn Easy Apply is easy to withdraw; company-site applications might not be). Re-apply with the correct PDF.

Catch it late and **let it go**. That company is done — move on. Don't crush the helper's morale over one or two slip-ups, but **reinforce the workflow** so it doesn't repeat.

### Is this workflow friendly to introverted students?

Very friendly. **All cold outreach is text-based — no phone calls, no in-person meetings**. The helper sends your prewritten messages; when someone replies, you reply over text. The entire process is **zero real-time conversation** until you actually get to an interview. And even then, the first 1-2 rounds are usually emails. This system is honestly a gift to introverts.

---

## Mentor's Note

I've seen two extreme types of students in job search.

**Type 1**: insists on doing everything alone. Won't show the resume to anyone (afraid of criticism), applies one at a time clicking manually (2-3 per day, then burnout), and three months in has fewer than 50 applications and barely 5 interviews. Eventually breaks down and starts questioning themselves.

**Type 2**: outsources everything. Has AI write the entire resume without reading it, has someone else search jobs, no-shows interviews — and even when an interview lands, falls apart instantly because they don't know what they applied to.

This lesson teaches **the middle path**: **own the things only you can own (thinking, judgment, replies, interviews); offload the things anyone can do (clicking, uploading, form-filling, mass-sending)**.

There's a common assumption — especially among students from cultures with strong "do it yourself" expectations — that **job search is "the student's job alone," and any family help signals dependency**. **That assumption is wrong.**

Job search in the US has always been a **team sport** — domestic students have career center counselors editing their resumes, alumni networks giving them referrals, family using their professional networks for warm intros. **Nobody actually does it solo.**

Students who don't have those built-in networks (especially international students, or anyone from a non-target school) often have only one resource they can actually mobilize: **family**. Whether family understands tech is irrelevant — what matters is whether family can click links, upload PDFs, and send messages. Pure execution work that anyone can do. **Using family help isn't dependency — it's building the team you need.**

As for mentors — **you can't fully edit your own resume alone**. You write a bullet, read it back, and think "yeah this is fine." Your mentor reads it and says "I have no idea what you actually did here." **That blind spot is invisible from the inside; only an outside reader catches it.** Even with great AI review, AI doesn't know what your specific mentor cares about or what your target industry values. **Human review is irreplaceable.**

After this lesson, you haven't just set up some tools. You've built a **social infrastructure for job search**: a shared space for you / mentor / helper to work in (student repo), a dashboard your mentor can watch (Google Sheet), and a hands-on workflow your helper can execute (parent-guide).

Once this infrastructure exists, **it carries you through the entire job search**, and even years later when you change jobs again — the structure stays the same, just the participants change (helper might become a spouse, mentor might become a senior in your industry).

Job search is a marathon, and **soloists don't go far**. Build the team early. Start early.

Wishing you a great offer soon — and a closer relationship with the people who helped you get there.

---

## Quick Reference

**Part 1: Student + Mentor**

- Student repo naming: `YYYY-MM-DD-[name]-job-search`
- Give the mentor GitHub Write access
- Put all 12 Skills under `.claude/skills/` (7 from `learn_build_resume` + 5 from this course)
- `profile/resume/role-*.md` (one per role)
- `profile/experiences/YYYY-MM-DD-*.md` (full case write-up per experience)
- `projects/project-*/` (designs for not-yet-built projects)
- Google Doc: multiple tabs for formatting, export 3 PDFs
- Bullet length: aim for 2 lines, OK with 1 line, avoid "1 line plus a few orphan words"
- One experience = 3-4 bullets: 1 overview + 3 expansions (contribution / tech / novelty / result)
- Tell the mentor you've drafted using your own preferred template — mentor reviews **content**, not template choice
- Platform matrix: LinkedIn = 1 account only (hard rule); other platforms (Indeed / Monster / ZipRecruiter / Dice...) can be matrixed, one role per account
- Multi-account names: same name is fine; if worried, use variants (middle initial, nickname); legal name only required at offer / onboarding
- Google Sheet: suggested 2 tabs (`applications` + `contacts`), with the outreach message column appended to `contacts`
- Weekly Monday: target 30-50 jobs; only do contact outreach for the 5-10 companies you most want (not every job)

**Part 2: Student + Family**

- Share one Google account (simplest)
- First-time login: student present for the verification code
- Bookmark Sheet + Doc in helper's browser
- Every Monday: student kicks off AI (short hands-on, then walk away) → helper executes (2-3 hrs)
- Helper **does**: click, upload, form-fill, send messages, mark the Sheet
- Helper **does NOT**: read JDs, judge, reply, modify
- Required doc: `parent-guide.md` (field cheat sheet + PDF cheat sheet + "if stuck, skip")
- Required meeting: 30 minutes, student and helper walk through both flows hands-on together
