# Upgrade Your AI Job Search System with Agent Skills

> This lesson picks up where the previous tutorial left off. If you've used prompt templates to generate job search prompts, this lesson teaches you a more advanced method: **use Agent Skills so the AI actively analyzes your profile, asks you clarifying questions, and dynamically writes the prompt for you**. Same inputs, same output locations, dramatically better results.

---

## Why This Lesson Is Worth Your Time

If you've done the earlier exercises, you've spotted an obvious problem: prompt templates work by **simply stacking** your resume, objective, and requirements into one long text. The downstream AI just sees a string. It cannot:

- Read your resume and recommend "given your background, prioritize these specific roles"
- Notice your objective is missing an H1B preference and proactively ask
- Adjust strategy based on whether you're a new grad or a senior
- Generate cold messages from multiple angles (alumni, project, skills, persona) for you to pick

Why can't templates do this? Because templates are pure string replacement. They don't **understand** your content.

**Agent Skills are different.** A Skill is a small program that reads your input and talks back. It will:

1. **Analyze** your resume, objective, and narrative to extract key fields
2. For any unclear or missing field, **ask you interactively** (multiple choice with a free-text fallback)
3. With your answers, **dynamically generate** a prompt tailored to your specific situation

Same source materials, but the resulting prompt is several times better.

> Prerequisite: you should have completed the **Claude Code Slash Command** lesson. If not, learn that first, otherwise you'll only know how to invoke these commands without understanding how to modify them.

---

## Prerequisites

**Tools you need:**

- **Claude Code** — the local terminal AI Agent. All three Slash Commands run here.
- **Claude for Chrome** — the browser-operating AI. Used to run the prompts that the first two Skills generate.
- **LinkedIn account** — logged in inside Chrome.

**Materials you need:**

Each Skill looks for your information in this priority order:

1. **Pasted inline in the conversation** — highest priority
2. **A path you specify** — for example, `/gen-job-search-prompt my resume is at path/to/another-resume.md`
3. **Default file locations** — fallback if you provide nothing

Default file locations:

- [profile/resume.md](./profile/resume.md) — your resume (essentially required)
- [profile/objective.md](./profile/objective.md) — your job goal (essentially required)
- [profile/narrative.md](./profile/narrative.md) — project depth notes (optional)
- [profile/job-description.md](./profile/job-description.md) — target JD (used by tools 2 and 3)
- [docs/contacts.md](./docs/contacts.md) — contact list (used by tool 3)

This three-tier fallback design matters: use default files for convenience, paste inline or specify paths for flexibility. You don't have to edit files every time you generate a prompt.

---

## The Three New Tools

This lesson uses three Slash Command Skills:

- `/gen-job-search-prompt` — find jobs
- `/gen-contact-finder-prompt` — find contacts
- `/gen-outreach-message` — batch-write cold messages

Each command accepts **additional requirements** after the command:

```
/gen-job-search-prompt this time only remote jobs, companies under 100 people
```

You can also **provide materials inline**:

```
/gen-job-search-prompt new resume, look at this:
[paste resume content]
```

Each tool is introduced below.

---

## Tool 1: /gen-job-search-prompt (Find Jobs)

### What It Does

Reads your resume + objective + any extra requirements, **asks you a few clarifying questions**, then writes a high-quality LinkedIn search prompt to [docs/linkedin-job-search-prompt.md](./docs/linkedin-job-search-prompt.md).

Fields the Skill asks about:

- How many jobs to find? (default 20)
- Experience level? (default Entry Level / 0-3 years)
- H1B sponsorship policy? (always asked — too critical to guess)
- Employment type? (Full-time / Contract / Intern)
- Posting recency window? (default 14 days)
- Location / remote preference?
- TSV data language: Chinese or English? (always asked — the candidate could be from either side)

### Compared to the Template Generator

**Template version:**

- Dumps the resume verbatim
- Dumps the objective verbatim
- "Additional Requirements" block is often empty
- Lets the downstream AI improvise

**Skill version:**

- Distills your materials + answers into **Hard Filters** (must-satisfy conditions) as a key-value list at the top of the prompt
- Hardcoded **Critical Reminders** section at the very top emphasizing the two most-missed filters: H1B policy and experience level
- Target roles are proactively **expanded to adjacent reachable roles** so the funnel doesn't get too narrow
- TSV header is locked to 19 Chinese columns matching your Google Sheets template exactly

### How to Use

1. Prepare [profile/resume.md](./profile/resume.md) and [profile/objective.md](./profile/objective.md)
2. In Claude Code, run:
   ```
   /gen-job-search-prompt
   ```
3. The Skill reads your materials and **asks you a batch of questions in one go** (no repeated interruptions). Each question has a default option and an "Other (specify)" free-text option.
4. After you answer, the prompt is written to [docs/linkedin-job-search-prompt.md](./docs/linkedin-job-search-prompt.md)
5. Open Claude for Chrome, log into LinkedIn, navigate to Jobs search, search the keywords you want, then paste the generated prompt to Chrome AI
6. The AI clicks, reads JDs, scores, and compiles results in your browser. It produces a 19-column TSV.
7. Copy the TSV into Google Sheets and you're ready to apply.

### Output

A 19-column TSV with Chinese headers aligned to your Google Sheets template:

```
申请日期	发布日期	关注度	公司	岗位分类	具体岗位名称	申请状态	国家	是否远程	工作类型	是否Sponsor H1B	公司简介	岗位描述简介	岗位和简历匹配度简要分析	招聘广告链接	深度调研报告链接	来源	公司联系人	重要邮件链接记录
```

13 columns are filled by the AI; 6 are left empty for you to fill in Google Sheets later (application date, interest level, application status, deep-dive research link, company contact, important email link).

---

## Tool 2: /gen-contact-finder-prompt (Find Contacts)

### What It Does

Reads the target JD + your resume, **asks you a few clarifying questions**, and writes a LinkedIn Contact Finder prompt to [docs/linkedin-contact-finder-prompt.md](./docs/linkedin-contact-finder-prompt.md).

Fields the Skill asks about:

- Outreach goal? (Referral / Info Chat / Hybrid / Other)
- Output language?
- Per-category counts? (default Alumni 5, Future Peer 5, Recruiter 3, HM 2)
- School strategy if you have multiple schools? (only asked when applicable)

### Compared to the Template Generator

The biggest upgrade is **JD distillation**:

**Template version:** dumps the full 100-plus-line JD into the prompt (half of which is company boilerplate). The downstream AI wades through it while searching for people.

**Skill version:** the Skill reads the JD first and extracts 9 key facts (company name / role / experience level / team / tech stack / location / sponsorship policy / salary / likely HM titles). The downstream AI mostly consumes these distilled facts. The raw JD still sits at the end of the prompt as a fallback reference.

Tokens saved: 70%-plus. Focus is sharper. Search quality is higher.

The Skill also bakes in three **Critical Reminders**:

- Confirm "Currently at [Company]" before adding anyone — LinkedIn search frequently returns ex-employees
- Skip "Open to Work" profiles — they cannot refer you and may be applying for the same role
- For Alumni: same school is enough; same major is a bonus, not a requirement

### How to Use

1. Copy the target JD into [profile/job-description.md](./profile/job-description.md), or paste it inline in the conversation
2. In Claude Code, run:
   ```
   /gen-contact-finder-prompt
   ```
3. Answer the batch of questions
4. The prompt is written to [docs/linkedin-contact-finder-prompt.md](./docs/linkedin-contact-finder-prompt.md)
5. Open Claude for Chrome, navigate to the company's LinkedIn page (for example, `linkedin.com/company/nasdaq`), paste the prompt
6. The AI finds people across four categories and outputs a TSV
7. Save the TSV to [docs/contacts.md](./docs/contacts.md) for tool 3

### Output

A 12-column TSV with English headers (finding people does not need to be as strict):

```
category	priority_score	name	title	location	school_match	connection_degree	recent_activity	linkedin_url	outreach_angle	notes	outreach_status
```

The new `priority_score` (1-10 AI score) drives sorting, so the highest-value contact is always row 1. `outreach_status` stays empty for you to update later with Contacted / Replied / Connected.

---

## Tool 3: /gen-outreach-message (Batch Cold Messages)

### What It Does

This is the **most unusual of the three**: it **does not generate a prompt**. It **generates the final messages directly**.

Why? Cold messages are pure text generation. They don't need browser operation. Claude Code can do it on its own. Adding "generate a prompt then copy to Claude for Chrome then run it" is one indirection too many.

Inputs: a contact TSV (from [docs/contacts.md](./docs/contacts.md) or pasted inline) plus the JD plus your resume. The Skill **batch-generates one cold message per contact** and writes everything into a single file: `docs/outreach/[company-slug].md`. Open the file, pick the message you want, copy, paste into LinkedIn.

### Compared to the Template Generator

Quality differences come in three places:

**1. Multi-angle, auto-routed by category.** The template version asks you to manually pick an "outreach key" each time. The Skill version has a built-in **angle library** (project overlap / AI builder persona / alumni / recruiter pitch / HM technical depth / recent-post hook) and routes each contact to the best-fit angle:

- Alumni → "school + project" angle
- Hiring Manager → "technical depth signal" angle
- Recruiter → "JD-matched project" angle
- Anyone with a relevant recent post → "recent-post hook" angle
- Otherwise → "AI builder persona + portfolio" fallback

You don't manage angle selection per person.

**2. Every message carries a project link, enforced.** Each message **must** carry one project or portfolio link (the Skill picks the best fit from your resume). This is the most important "proof" in cold outreach.

If your resume has zero project links / GitHub / personal site, the Skill stops and tells you to add one. Empty messages are not allowed to ship.

**3. Strict style enforcement (avoids the obviously-AI trap).**

- **No dashes** (`—`, `–`, ` - `, ` -- `), the biggest AI tell
- **No AI cliches** ("I hope this message finds you well" / "I came across your profile" / 6 other classics)
- **No corporate buzzwords** (synergies, leverage, ecosystem, touch base, etc.)
- **Conversational but slightly formal** — `Hi [Name],` not `Dear` and not `Hey`
- **300-character cap** (LinkedIn Connection Request limit)
- After generation, the Skill scans the output and rewrites any violation
- **Per-category opener rules**: Recruiter and Hiring Manager messages MUST name the target job in the first sentence; Future Peer and Alumni messages MUST NOT name the job in the first sentence (save those characters for the hook)
- **Identity facet rotation** so the batch doesn't read like the same template ten times

### Interactive Q&A

The Skill asks you 4 questions (in one batch):

- **Channel** — Connection request (300 char) / InMail or DM after connect / Other
- **Outreach goal** — Info Chat / Referral / Hybrid / Just Connect / Other
- **Output language** — English / Chinese / Other
- **Tone** — the Skill infers humble-student / peer / senior from your resume; you confirm or override

If something material is missing (e.g. resume has no project link, JD is missing), the Skill asks for it. **It will not improvise** on insufficient input.

### How to Use

1. Prepare [docs/contacts.md](./docs/contacts.md) (output from tool 2) and [profile/job-description.md](./profile/job-description.md)
2. In Claude Code, run:
   ```
   /gen-outreach-message
   ```
3. Answer the 4 questions
4. The file is written to `docs/outreach/[company-slug].md`
5. Open the file, scroll top to bottom in priority order, copy each message you want to send (it sits inside a markdown code block for one-click copy), paste into LinkedIn

### Output File Structure

One `##` section per contact, containing: role / category / LinkedIn URL / Skill-routed angle / message (in a code block, one-click copy) / character count / a one-line routing rationale.

Example:

```markdown
## Rachel Scherer

- **Role**: Campus Recruiting Lead, Americas, Nasdaq
- **Category**: Recruiter
- **LinkedIn**: https://linkedin.com/in/rachel-ann-scherer/
- **Angle**: A4 — Recruiter pitch + JD-matched project

​```
[message text under 300 chars]
​```

`287 / 300` chars

Why this angle: Recruiter who routes this req; resume has a matching RAG agent project, so a direct pitch is most efficient.
```

Copy and paste.

---

## Complete Workflow Example

Suppose you want to apply for the Data Scientist - Graduate role at Nasdaq.

### Step 1: Find Jobs (open a new conversation in Claude Code)

```
/gen-job-search-prompt
```

Answer a few questions (target 30 jobs / must sponsor H1B / Entry Level only / TSV in Chinese / etc.). The Skill writes [docs/linkedin-job-search-prompt.md](./docs/linkedin-job-search-prompt.md).

Open Claude for Chrome, log into LinkedIn Jobs, search "Data Scientist", paste the prompt. Chrome AI filters 30 jobs and outputs the TSV. You save it to Google Sheets.

### Step 2: Pick Nasdaq, Find Contacts (new conversation)

Copy Nasdaq's full JD into [profile/job-description.md](./profile/job-description.md), or paste it inline.

```
/gen-contact-finder-prompt
```

Answer the questions (English output / Alumni 5, Peer 5, Recruiter 3, HM 2 / Hybrid outreach goal / etc.). The Skill writes [docs/linkedin-contact-finder-prompt.md](./docs/linkedin-contact-finder-prompt.md).

Open Claude for Chrome, navigate to `linkedin.com/company/nasdaq`, paste the prompt. Chrome AI finds 15 contacts. You save them to [docs/contacts.md](./docs/contacts.md).

### Step 3: Batch Cold Messages (new conversation)

```
/gen-outreach-message
```

Answer the 4 questions (Connection request 300 / Hybrid / English / Humble student). The Skill generates one message per contact, all 15 in one file: `docs/outreach/nasdaq.md`.

Open the file. Start with the highest-priority contact. Copy each message, paste into LinkedIn, send.

Done.

---

## What to Do After This Lesson (Course Deliverable)

This lesson is not just an exercise. The point is for you to **actually start systematic job hunting**. After you've walked the workflow once end-to-end, formally begin **weekly targeted applications + outreach**:

1. **Run the three tools once a week** — find new jobs, pick 2-3 of the most attractive companies, find contacts for each, batch-generate outreach messages
2. **Maintain a Google Sheet tracking every application** — copy the 19-column TSV header from tool 1's output as your sheet header; one row per new application. Sheet name suggestion: `[Your Name] - Job Tracker`
3. **Update weekly** — application date, application status (Applied / Interviewing / Rejected / Offer), company contact (who you reached out to and the reply state)

Why Google Sheets and not something else? It's cross-device, supports sorting and filtering, and is easy to share later if you ever want to. Far better than tracking applications in your head, chat threads, or email drafts.

**This is the only mandatory deliverable for this lesson.** Learning the three tools without applying = no learning happened.

> **Want to bring in a mentor or a parent?** If you're planning to co-edit your resume with a mentor, or have a family member help with the grunt work (opening links, uploading the right PDF, filling out forms), that's a separate workflow covered in the next lesson (Branch 04). For now, focus on getting the **solo workflow** running cleanly on your own. Don't rush to spin up a shared collaboration repo or share your sheet yet — wait until you've finished the next lesson and set everything up together.

---

## Frequently Asked Questions

### Can I skip the profile/ files entirely and paste my resume in the chat?

Yes. Every Skill prefers conversation content over file content. For example:

```
/gen-job-search-prompt here's my resume:
[paste resume content]

Job goal: entry level AI engineer, need H1B sponsor, remote preferred, target 20 jobs
```

The Skill will use the chat content and ignore the profile/ files.

### Do I always open a new conversation?

**Strongly recommended.** Open a new conversation each time you regenerate a prompt, for two reasons:

1. Fresh context, no irrelevant history polluting the AI
2. Your inputs may temporarily change (different resume, different target company, different outreach goal); stale info from old conversations interferes

### Does tool 3 require a project link in my resume?

Yes. If your resume has zero project links / GitHub / personal site URL, the Skill stops and asks you to add one. This protects message quality. Cold messages without proof are empty noise.

If you genuinely haven't built anything yet, build a mini project, put it on GitHub, then come back.

### The Skills ask too many questions, that's annoying

Each Skill asks at most 4-7 questions, **all in one batch**. No repeated interruptions. The questions are all about critical fields (H1B policy / experience level / target count / outreach goal). Spending one minute confirming these is worth it because the resulting prompt is reused for weeks.

If you don't want to think, pick the default options (every question has a default recommendation).

### Which Claude for Chrome?

You need **Claude for Chrome** (the browser-operating Claude). The regular Claude web app cannot operate LinkedIn.

Tool 3 (cold message) does NOT need Claude for Chrome. Claude Code locally is enough.

### Can I still use the old prompt_generator.py?

Yes. The three Skills coexist with the old `prompt_generator.py` template generator. They are **two parallel generators** writing to the same output paths. Use whichever you prefer.

Recommended: the Skill version. Quality is much better.

---

## Mentor's Note

Why did I upgrade this lesson from "template stitching" to "Agent Skills"?

Because I've watched many students get stuck at the same point: **they spend hours organizing their resume and objective, then the template stitches that information into a flat dump for the AI. The AI cannot tell which fields are deal-breakers (H1B must sponsor) and which are nice-to-haves (company size).**

Result: the AI spends 40 minutes browsing LinkedIn, returns 30 jobs, and half don't sponsor H1B. All the effort wasted.

The template's core problem is that it has **no judgment**. It only copies and pastes.

Agent Skills give you that layer of judgment. After reading your materials, the Skill **proactively** asks "are you sure about entry level only?" and "are you sure you need H1B sponsorship?", then writes those answers as hard filters at the most visible spot in the prompt, so the downstream AI cannot miss them.

This isn't a technical upgrade. It's a **mindset upgrade**.

There's a saying in software: "Garbage in, garbage out."

Same in job hunting: an imprecise prompt produces imprecise jobs, contacts, and messages. Agent Skills make sure the "precise" step is done right.

After this lesson, you don't just know three new commands. You've learned a paradigm: **how to make AI actually understand what you need**. This paradigm applies far beyond job hunting. Any high-quality task you want AI to do (write a report, organize materials, do research) follows the same pattern: **don't stitch; analyze, interact, dynamically generate**.

Good luck. Go land an offer.

---

## Quick Reference

**Three commands:**

- `/gen-job-search-prompt` — find jobs
- `/gen-contact-finder-prompt` — find contacts
- `/gen-outreach-message` — batch cold messages

**Default input locations:**

- `profile/resume.md` — resume
- `profile/objective.md` — job goal
- `profile/narrative.md` — project depth (optional)
- `profile/job-description.md` — target JD (tools 2, 3)
- `docs/contacts.md` — contact list (tool 3)

**Default output locations:**

- `docs/linkedin-job-search-prompt.md` — tool 1 output
- `docs/linkedin-contact-finder-prompt.md` — tool 2 output
- `docs/outreach/[company-slug].md` — tool 3 output

**General usage:**

```
/[command] [additional requirements or pasted materials]
```

You don't have to add anything. The Skill uses defaults. You can:

- Just run `/gen-job-search-prompt` (uses defaults)
- `/gen-job-search-prompt only remote jobs this time` (add requirements)
- `/gen-job-search-prompt new resume: [paste]` (temporarily replace materials)
- `/gen-job-search-prompt resume is at path/to/another.md` (point to a different path)

All three patterns work.
