---
name: gen-outreach-message
description: Batch-generate LinkedIn cold outreach messages for ALL contacts in a contact list (typically docs/contacts.md), one message per contact, in a single output file. For each contact, automatically routes to an angle from a predefined library based on category (Alumni / Future Peer / Recruiter / Hiring Manager), JD overlap, and the contact's signals (school match, recent post). Every message carries one project or portfolio link. Strictly enforces conversational-slightly-formal style with zero em-dashes and zero AI cliches. Writes to docs/outreach/[company-slug].md. Use when the user wants to draft outreach for an entire contact list at once.
argument-hint: "[optional: company name override, or extra instructions]"
allowed-tools: Read, Write, Glob, AskUserQuestion
---

# Generate LinkedIn Outreach Messages (Batch)

Produces ONE markdown file at `docs/outreach/[company-slug].md` containing one cold outreach message for EACH contact in the contact list. The user opens the file, reviews top-to-bottom, copies the message they want, pastes into LinkedIn.

## What this Skill does so the user does not have to

- **Picks the right angle per contact.** Alumni get the alumni hook. Hiring Managers get a technical-depth hook. Recruiters get a JD-aligned pitch. Etc. The angle library is baked in; the user does not have to micromanage angle choice per person.
- **Bakes in a project or portfolio link in every message.** No vague "I'm interested in your company" messages.
- **Enforces conversational style and the channel character cap** (300 chars for LinkedIn Connection Requests).
- **Processes the full list in one run** so the user can review the whole batch in one read.

## Inputs (priority: conversation > files)

### Contacts (required)

1. Inline in the conversation: TSV pasted in chat (either the 12-column format from `gen-contact-finder-prompt`, or the older 9-column format from `docs/contacts.md`). Parse tolerantly — only the columns `name`, `title`, `category`, `linkedin_url` are strictly required. `school_match`, `recent_activity`, `priority_score` improve quality if present.
2. Fall back to `docs/contacts.md` (parse the TSV inside the fenced code block).

### Job Description (required)

1. Inline.
2. Fall back to `profile/job-description.md`.

The JD is used to:
- Identify what the company / team is building (drives the company-build-overlap angle).
- Provide the company name (used to slug the output filename).
- Inform the technical-depth signal for Hiring Manager messages.

### Candidate resume + background (required)

1. Inline.
2. Fall back to:
   - `profile/resume.md` (required — MUST contain at least one project link or portfolio URL; if none found, stop and tell the user to add a link)
   - `profile/narrative.md` (optional — adds project depth)
   - `profile/objective.md` (optional — tone inference)
   - `profile/code-message-out-reach-key.md` (optional — user-provided angle seed / hint / override)

## Output

- **Location**: `docs/outreach/[company-slug].md`
- **One file per run.** Overwrite if it exists.
- **Slug**: derived from the JD's company name, kebab-cased ASCII. Example: `American Express` → `american-express`. Strip suffixes like `, Inc.` and `LLC`. If the company name cannot be parsed, fall back to `docs/outreach/messages.md`.
- **Create `docs/outreach/` if it does not exist.**

## Workflow

### Step 1 — Gather inputs

Read all required inputs using the priority order above. If contacts or JD is missing, stop with a clear error message naming what is needed.

### Step 2 — Build the candidate's link pool

Scan resume + narrative for every public URL (project demo, GitHub repo, blog post, personal portfolio site). For each, capture:

- The URL (prefer short URL if both short and long exist)
- A one-line description of what it is
- The tech stack it demonstrates

This is the **link pool**. Every generated message must pull exactly one link from this pool.

**Hard requirement**: if the pool is empty, STOP. Print a clear message: "No project or portfolio links found in resume/narrative. Add at least one before running this Skill."

### Step 3 — Parse contacts

Group contacts by category: `Alumni`, `Future Peer`, `Recruiter`, `Hiring Manager`. For each contact, capture:

- `name`, `title`, `category`, `linkedin_url`
- `school_match` (if present)
- `recent_activity` (if present)
- `priority_score` (if present in 12-col format)

### Step 4 — Infer candidate tone

| Signal in resume | Inferred tone |
|---|---|
| New grad or internships only, less than 2 years professional | **Humble student** |
| 2-5 years professional, mid-IC | **Peer** |
| 5+ years senior IC or manager | **Senior** |

Surface the inferred tone in the Step 5 question batch.

### Step 5 — Ask the user (batched, ONE AskUserQuestion call)

Ask these in a single call. Every question has a free-text "Other (specify)" option.

1. **Channel**: `Connection request — 300 char cap (default)` / `InMail or DM after connect — aim 300-500 chars` / Other.
2. **Outreach goal**: `Hybrid — chat first, soft path to referral (default)` / `Info chat — no ask` / `Referral — direct ask` / `Just connect` / Other.
3. **Output language**: `English (default)` / `Chinese (中文)` / Other.
4. **Tone**: Show inferred tone, allow override.

**Note**: angles are NOT a user question. They are predefined and auto-routed per contact (see Angle Library below).

### Step 6 — Route an angle for every contact

Use the Angle Library + Routing Rules in the next section.

## Angle Library (baked into this Skill)

The Skill picks one of these per contact. Each angle has a hook pattern; the actual sentence wording is generated fresh per contact (do not copy these patterns verbatim — they are templates for shape, not text).

| # | Angle | Hook pattern (paraphrase) | Best for |
|---|---|---|---|
| A1 | **Company-build overlap** | "Saw your team is building [X from JD]. I shipped [matching project] (link)." | Future Peer, Hiring Manager |
| A2 | **AI-builder persona + portfolio** | "I'm an AI builder who likes shipping production [X]. Portfolio: link. Your team's work overlaps mine." | HM, Recruiter (fallback) |
| A3 | **Alumni warmth + project** | "Fellow [School] grad. Just built [project] (link). Saw you're doing [their work] at [Company]." | Alumni |
| A4 | **Recruiter pitch + JD-matched project** | "Saw you're hiring for [role]. I just shipped [matching project] (link) that maps to the JD." | Recruiter (when fit is concrete) |
| A5 | **Technical depth signal** | "Noticed your team's work on [their specialty]. I built [related project] tackling similar (link). Brief chat?" | HM (when team direction visible in JD) |
| A6 | **Recent post / mutual hook** | "Saw your post on [topic]. Took a similar approach in [my project] (link)." | Any category if `recent_activity` provides a hook |

### Routing rules (apply in this order, first match wins)

1. If `recent_activity` reveals a topic that overlaps a candidate project → **A6**.
2. If category is `Alumni` AND `school_match` is set → **A3**.
3. If category is `Recruiter` AND the JD lists a tech stack the candidate clearly matches → **A4**, else fall through.
4. If category is `Hiring Manager` AND the JD describes a clear team direction (e.g. "Agentic AI", "RAG infrastructure") → **A5**, else fall through.
5. If category is `Future Peer` AND there is concrete company-build overlap with a candidate project → **A1**.
6. Default → **A2** (AI-builder persona).

If `profile/code-message-out-reach-key.md` exists and clearly expresses a preference (e.g. "always lead with the SMB lending demo for fintech contacts"), let it override the routing.

### Step 7 — Write one message per contact

For each contact, generate one message using the routed angle. Each message MUST:

- **Open with the angle's hook**, adapted to this person's specifics (their name, their role, the relevant resume project).
- **Carry exactly ONE link** from the link pool. Pick the link best matched to the angle:
  - Project angles (A1, A3, A4, A5, A6) → project demo link.
  - Persona angle (A2) → portfolio URL.
- **State the value or relevance** in one short sentence.
- **Close with the chosen Outreach Goal** (info chat / referral / connect).
- **Fit the channel's char cap.**
- **Pass the Style Rules below.**

Greeting: `Hi [First Name],` is the default.

## Style Rules (enforce strictly; rewrite any violation before writing the file)

### Forbidden punctuation

- Em-dash `—` (U+2014)
- En-dash `–` (U+2013)
- ` - ` (hyphen with surrounding spaces, used as sentence pause)
- ` -- ` (double hyphen)

Hyphens inside compound words are FINE: `well-known`, `data-driven`, `15-min`, `state-of-the-art`. The rule targets dashes used as pauses, asides, or appositives. Use commas, periods, parentheses, or split sentences instead.

### Forbidden AI cliches (zero tolerance, English or translated)

- "I hope this message finds you well"
- "I am reaching out because"
- "I came across your profile"
- "I would love to connect"
- "Your work / profile is truly inspiring"
- "I am writing to express my interest"
- "I noticed you are doing amazing work"
- "It would be a great honor"
- Any opener that sounds like a cover letter

### Tone target: conversational, slightly formal

Think "how a thoughtful 25-year-old would actually type a LinkedIn message to a stranger they want to meet":

- Contractions are preferred: `I'm`, `you're`, `it's`, `we're`.
- Greeting: `Hi [First Name],` default. Not `Dear`. Not `Hey`.
- Short sentences. Subject, verb, object. No padding.
- Forbidden corporate buzzwords: `synergies`, `leverage`, `ecosystem`, `value-add`, `unlock`, `circle back`, `touch base`, `align`, `bandwidth`.
- No emoji unless the user explicitly asks.
- Periods at the end of sentences.
- Sound like a builder talking about their work, not a marketer pitching it.

### Link rules

- One link per message. From the link pool.
- Prefer short URLs.
- Place inline with parens, e.g., `(demo: tinyurl.com/abc)`, or right after the relevant claim.

### Length rules

- **Connection request channel**: hard 300 char cap. Count and report. If over, trim until it fits.
- **InMail / DM channel**: aim 300-500 chars. Long messages get ignored.

## Step 8 — Style check pass

Before writing the file, scan every message for:

1. Forbidden punctuation → rewrite.
2. Forbidden cliches → rewrite.
3. Corporate buzzwords → rewrite.
4. Char count over channel cap → trim.
5. Missing link (every message must have one) → add the best-fit link.

Do not lower the bar. Re-generate the offending message rather than ship a violation.

## Step 9 — Write the output file

Create `docs/outreach/` if it does not exist. Write the file at `docs/outreach/[company-slug].md` using exactly this structure:

````markdown
# Outreach Messages — [Company]

**Generated**: YYYY-MM-DD
**Goal**: [chosen goal]
**Channel**: [chosen channel]
**Tone**: [chosen tone]
**Language**: [chosen language]
**Total contacts**: N

---

## [Person Full Name]

- **Role**: [Title]
- **Category**: [Alumni / Future Peer / Recruiter / Hiring Manager]
- **LinkedIn**: [URL]
- **Angle**: [A# — Angle Name]

```
[message text, copy-ready]
```

`[char count] / [cap]` chars

Why this angle: [one short sentence on why this routing made sense for this person.]

---

## [Next Person]
...
````

**Ordering rule** — within the file, order contacts by:

1. If the input had `priority_score`, sort descending by score.
2. Otherwise, sort by category in this order: Alumni > Future Peer > Recruiter > Hiring Manager.
3. Within ties, preserve the input list order.

The message text goes inside a triple-backtick fenced code block so the user can copy with one click.

## Step 10 — Report

Print a brief summary to the user:

- Output file path
- Total contacts processed
- Breakdown by category
- Distribution of routed angles (e.g. "A3 Alumni: 4, A4 Recruiter: 3, A5 HM: 2, A2 fallback: 3")

Do NOT echo the message contents back into the chat. The file is the deliverable.

## Out of scope

- **Single-contact mode is not supported.** The Skill always processes the full contact list. If the user wants only one message, they edit the file or paste a single-row TSV inline (the Skill will still produce a one-row file).
- **Follow-up messages** (after a reply or after a no-reply) are not this Skill's job.
- **In-place edits** to an existing message are not supported. Re-run the Skill for a fresh batch.
- **Multi-variant per contact** is removed. One angle per contact, picked automatically. If the user wants a different angle for one person, they re-run with `profile/code-message-out-reach-key.md` updated, or manually edit the output file.
