---
name: gen-job-search-prompt
description: Generate a high-quality LinkedIn job search prompt tailored to the user's profile. Reads resume/background from the conversation if provided, otherwise from profile/resume.md and profile/objective.md. Interactively asks the user multiple-choice questions for any unclear criteria (H1B policy, experience level, target roles, output language, target count, recency, etc.), then writes a structured prompt to docs/linkedin-job-search-prompt.md. Use when the user wants to (re)generate the LinkedIn job search prompt.
argument-hint: "[optional: extra instructions or inline resume/background]"
allowed-tools: Read, Write, Glob, AskUserQuestion
---

# Generate LinkedIn Job Search Prompt

Produce `docs/linkedin-job-search-prompt.md` — a long, structured prompt the user pastes into Claude for Chrome to browse LinkedIn Jobs and produce a ranked TSV.

## Inputs

### Resume + background context

Use whichever the user has provided. Priority order:

1. **Inline in the current conversation** — if the user has already pasted resume content, described their background, or attached files in this chat, use that as the primary source.
2. **Files in `profile/`** — only when no inline content is available, read:
   - `profile/resume.md`
   - `profile/objective.md`
   - `profile/narrative.md` (optional)
   - `profile/job-search-additional-requirements.md` (optional)

If neither source is available, ask the user to either paste their resume or create `profile/resume.md`.

### Structural template (always required)

- `docs/linkedin-job-search-prompt.example.md` — read this as the structural template for the output.

## Output

- `docs/linkedin-job-search-prompt.md` (overwrite)

## Workflow

### Step 1 — Gather resume + background

Collect resume and background context using the priority order above.

### Step 2 — Analyze the resume and propose criteria

Analyze the resume and background. For each field below, decide whether it is **resolved** from the inputs or **needs user confirmation**:

| Field | What "resolved" means |
|---|---|
| `target_roles` | A concrete role list. **Always propose adjacent / reachable roles** in addition to the stated target — student may be able to reach broader categories. Don't narrow the funnel. |
| `experience_level` | A concrete band. For students / new grads default to `Entry Level / New Grad / 0-3 years`. |
| `h1b_policy` | Explicit `Required` or `Not needed`. **Always confirm** — too critical to guess. |
| `target_count` | A specific integer. Default `20`. |
| `country_location` | Country list, or `Any`. |
| `remote_preference` | `Remote` / `Hybrid` / `On-site` / `Any`. |
| `employment_type` | `Full-time` / `Contract` / `Internship`. |
| `posting_recency` | Days. Default `14`. |
| `industry_preference` | Industry list, or `Any`. |
| `salary_expectation` | Number, range, or `Not specified`. |
| `preferred_skills` | Tech stack list extracted from resume. |
| `output_language` | Language for the TSV data values: `English` / `Chinese (中文)` / `Other`. **Always confirm** — candidate may be Chinese or English-speaking. |

**Never guess.** Fields marked "Always confirm" go into the question list even if the profile looks clear.

**Target roles guidance**: when proposing role options, include both the candidate's stated target AND adjacent roles you derived from the resume (e.g., if resume shows AI/ML internships, also offer "Data Engineer", "MLOps Engineer", "Software Engineer — AI-focused" as reachable adjacent options). Let the user pick which to include. Goal: widen the funnel, not narrow it.

### Step 3 — Build a batched question list

For every field that needs confirmation, prepare a multiple-choice question. **Every question MUST include a free-text "Other (specify)" option** so the user can override the suggested options.

Defaults to seed as the first option in each question:

| Field | Default first option |
|---|---|
| `target_count` | `20` |
| `posting_recency` | `14 days` |
| `employment_type` | `Full-time only` |
| `remote_preference` | `Any` |
| `experience_level` | `Entry Level / 0-3 years (exclude Senior+)` |
| `output_language` | (no default — must ask) |
| `h1b_policy` | (no default — must ask) |

### Step 4 — Ask the user, batched

Call `AskUserQuestion` **once** with ALL open questions in a single call. Do not ask one at a time. The generated prompt is reused for weeks, so spending one minute up front to clarify everything is worth it.

After the user responds, lock every field's final value.

### Step 5 — Generate the prompt

1. Read `docs/linkedin-job-search-prompt.example.md`.
2. **Strip every `<!-- ... -->` HTML comment block.** The final prompt must contain zero HTML comments.
3. Replace each `[[PLACEHOLDER]]` token with the resolved value:
   - Hard filter placeholders: `[[TARGET_COUNT]]`, `[[EXPERIENCE_LEVEL]]`, `[[H1B_POLICY]]`, `[[EMPLOYMENT_TYPE]]`, `[[POSTING_RECENCY]]`, `[[COUNTRY_LOCATION]]`, `[[REMOTE_POLICY]]`
   - Soft preference placeholders: `[[TARGET_ROLES]]`, `[[PREFERRED_SKILLS]]`, `[[INDUSTRY_PREFERENCE]]`, `[[COMPANY_STAGE]]`, `[[SALARY_EXPECTATION]]`
   - Output placeholder: `[[OUTPUT_LANGUAGE]]`
   - Content placeholders: `[[RESUME_CONTENT]]`, `[[OBJECTIVE_CONTENT]]`, `[[NARRATIVE_CONTENT]]`, `[[ADDITIONAL_REQUIREMENTS]]` — inline the full content of the corresponding source (or `N/A` if missing/empty).
4. **Preserve the TSV header row in Chinese**, exactly as it appears in the example.
5. Write the result to `docs/linkedin-job-search-prompt.md` (overwrite).

### Step 6 — Report

Print a short summary:

- Which fields were resolved directly from the resume / background
- Which fields were resolved from user answers
- The output path

Do NOT echo the contents of the generated prompt back to the user.

## TSV Header Contract

The TSV header row in the generated prompt MUST be exactly this string — 19 Chinese column names separated by single tab characters, in this exact order:

```
申请日期	发布日期	关注度	公司	岗位分类	具体岗位名称	申请状态	国家	是否远程	工作类型	是否Sponsor H1B	公司简介	岗位描述简介	岗位和简历匹配度简要分析	招聘广告链接	深度调研报告链接	来源	公司联系人	重要邮件链接记录
```

Do NOT translate to English. Do NOT reorder. Do NOT add or remove columns. The user's Google Sheets template depends on this exact header.
