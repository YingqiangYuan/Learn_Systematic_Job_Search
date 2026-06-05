---
name: gen-contact-finder-prompt
description: Generate a high-quality LinkedIn Contact Finder prompt tailored to a specific job opportunity. Distills the JD into key facts (instead of dumping raw boilerplate), extracts candidate leverage (schools, portfolio, visa context) from resume, asks the user multiple-choice questions for outreach goal, output language, per-category counts, and school strategy, then writes a structured prompt to docs/linkedin-contact-finder-prompt.md. Use when the user wants to (re)generate the LinkedIn Contact Finder prompt for a target job.
argument-hint: "[optional: extra instructions or inline JD / resume]"
allowed-tools: Read, Write, Glob, AskUserQuestion
---

# Generate LinkedIn Contact Finder Prompt

Produce `docs/linkedin-contact-finder-prompt.md` — a long, structured prompt the user pastes into Claude for Chrome to navigate a target company's LinkedIn page and find contacts (Alumni, Future Peer, Recruiter, Hiring Manager) for a specific job opportunity.

## Inputs

### Job Description + resume + background

Use whichever the user has provided. Priority order (the conversation always wins — every prompt regeneration should start with a fresh chat):

1. **Inline in the current conversation** — if the user has pasted a JD, resume, or background info in the chat, use that as the primary source.
2. **Files in `profile/`** — only when no inline content is available, read:
   - `profile/job-description.md` (the target JD)
   - `profile/resume.md`
   - `profile/objective.md` (optional — for visa / level context)
   - `profile/narrative.md` (optional — for portfolio leverage)

If neither source is available for JD or resume, stop and ask the user to either paste them or create the file.

### Structural template (always required)

- `docs/linkedin-contact-finder-prompt.example.md` — read this as the structural template for the output.

## Output

- `docs/linkedin-contact-finder-prompt.md` (overwrite)

## Workflow

### Step 1 — Gather JD + resume + background

Collect from the priority order above.

### Step 2 — Distill the JD into Key Facts

Read the raw JD and extract these structured facts. Do NOT paste the raw JD into the Key Facts block — that's the whole point of distillation. The raw JD goes into a separate reference section at the end of the generated prompt.

| Field | What to extract |
|---|---|
| `company` | Full company name (note subsidiary vs parent if relevant) |
| `job_title` | Exact title from the posting |
| `seniority_level` | One of `IC-Entry`, `IC-Mid`, `IC-Senior`, `Manager`, `Director`. Infer from title + years-of-experience clue |
| `team_or_department` | Team / department name if stated; else best guess |
| `tech_stack` | Concrete tech list (languages, frameworks, cloud, tools) |
| `location` | City + remote/hybrid/onsite signal |
| `sponsorship_signal` | One of `Yes`, `No`, `Case-by-case`, `Unknown` based on JD language |
| `salary_range` | If listed, else `Not stated` |
| `hm_title_predictions` | 2-4 likely Hiring Manager titles, e.g. for `AI Engineer II — Agentic AI` → `AI/ML Engineering Manager`, `Head of AI Engineering`, `Director of Engineering — AI` |

### Step 3 — Distill the candidate from resume + objective + narrative

| Field | What to extract |
|---|---|
| `candidate_name` | Full name from resume |
| `schools` | All schools, each with degree, major, graduation year. Order most-recent-first. |
| `current_title_or_level` | Latest title / level (or "New Grad" if no professional title yet) |
| `skills_overlap` | Subset of candidate skills that match the JD's tech_stack — this is what makes them a credible peer |
| `portfolio_hooks` | Portfolio URLs, demo URLs, distinctive project names from resume / narrative. These become outreach hooks. |
| `visa_context` | E.g., `F1 OPT, needs H1B`, or `US Citizen / GC`, or `Not stated`. From objective.md primarily. |

### Step 4 — Build the question list

For every field below, prepare a multiple-choice question. **Every question MUST include a free-text "Other (specify)" option.**

**Always ask** (do not skip even if the profile seems clear):

| Field | Options (default first) |
|---|---|
| `outreach_goal` | `Referral (direct ask)` / `Info Chat (curious framing, no ask)` / `Hybrid (chat first, natural transition to referral)` / `Other` |
| `output_language` | (no default — must ask) `English` / `Chinese (中文)` / `Other` |

**Ask if multiple schools detected**:

| Field | Options |
|---|---|
| `school_strategy` | `Search all schools` / `Most recent (e.g., Master) only` / `Oldest (e.g., Bachelor) only` / `Other` |

**Ask with defaults seeded**:

| Field | Default first option |
|---|---|
| `alumni_count` | `5` |
| `peer_count` | `5` |
| `recruiter_count` | `3` |
| `hm_count` | `2` |

**Optional free-text** (one question, free-text only — no fixed options):

- `exclusions` — "Anyone you already have contact with or want to skip? (Optional, leave blank if none)"

### Step 5 — Ask the user, batched

Call `AskUserQuestion` **once** with ALL open questions in a single call.

After the user responds, lock every field's final value.

### Step 6 — Generate the prompt

1. Read `docs/linkedin-contact-finder-prompt.example.md`.
2. **Strip every `<!-- ... -->` HTML comment block.** Zero HTML comments in the final output.
3. Replace each `[[PLACEHOLDER]]`:
   - JD Key Facts: `[[COMPANY]]`, `[[JOB_TITLE]]`, `[[SENIORITY_LEVEL]]`, `[[TEAM_DEPT]]`, `[[TECH_STACK]]`, `[[LOCATION]]`, `[[SPONSORSHIP_SIGNAL]]`, `[[SALARY_RANGE]]`, `[[HM_TITLE_PREDICTIONS]]`
   - Candidate Key Facts: `[[CANDIDATE_NAME]]`, `[[SCHOOLS]]`, `[[CURRENT_TITLE]]`, `[[SKILLS_OVERLAP]]`, `[[PORTFOLIO_HOOKS]]`, `[[VISA_CONTEXT]]`
   - Search targets: `[[ALUMNI_COUNT]]`, `[[PEER_COUNT]]`, `[[RECRUITER_COUNT]]`, `[[HM_COUNT]]`, `[[TOTAL_COUNT]]` (sum)
   - User-chosen: `[[OUTREACH_GOAL]]`, `[[OUTPUT_LANGUAGE]]`, `[[SCHOOL_STRATEGY]]`, `[[EXCLUSIONS]]`
   - Raw references: `[[FULL_JD]]` (full JD text), `[[RESUME_CONTENT]]` (full resume text)
4. **Preserve the TSV header row in English**, exactly as in the example.
5. Write the result to `docs/linkedin-contact-finder-prompt.md` (overwrite).

### Step 7 — Report

Print a short summary:
- Which fields were distilled from JD / resume
- Which came from user answers
- Output path

Do NOT echo the contents of the generated prompt back to the user.

## TSV Header Contract

The TSV header row in the generated prompt MUST be exactly this 12-column English string, in this exact order:

```
category	priority_score	name	title	location	school_match	connection_degree	recent_activity	linkedin_url	outreach_angle	notes	outreach_status
```

Do NOT translate. Do NOT reorder. Do NOT add or remove columns.

Column ownership:
- AI-filled: columns 1-11 (`category` through `notes`)
- User-filled (leave empty): column 12 (`outreach_status`)
