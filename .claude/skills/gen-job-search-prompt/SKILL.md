---
name: gen-job-search-prompt
description: Generate a high-quality LinkedIn job search prompt tailored to the user's profile. Reads profile/resume.md, profile/objective.md, and optional narrative/additional-requirements files; interactively asks the user multiple-choice questions for any unclear criteria (H1B policy, experience level, target count, recency, etc.); then writes a structured prompt with explicit hard filters and a strict 19-column Chinese TSV output spec to docs/linkedin-job-search-prompt.md. Use when the user wants to (re)generate the LinkedIn job search prompt.
argument-hint: "[optional: extra instructions to override defaults]"
allowed-tools: Read, Write, Glob, AskUserQuestion
---

# Generate LinkedIn Job Search Prompt

This Skill produces `docs/linkedin-job-search-prompt.md` — a long, structured prompt the user pastes into Claude for Chrome to browse LinkedIn Jobs and produce a ranked TSV.

The Skill exists because the old `prompt_generator.py` (string-substitution) cannot infer the hard constraints (H1B, experience level, target count, etc.) that the downstream AI MUST respect. This Skill actively extracts those constraints and **asks the user** to fill any gaps before generating the prompt.

This Skill is **independent** of `prompt_generator.py` — both generators coexist and both write to the same output path. The Skill never touches `*.template.md` or `prompt_generator.py`.

## Inputs (files to read)

Required (abort if missing):
- `profile/resume.md`
- `profile/objective.md`
- `docs/linkedin-job-search-prompt.example.md` (structural template — DO NOT EDIT, only read)

Optional (treat as empty if missing):
- `profile/narrative.md`
- `profile/job-search-additional-requirements.md`

## Output

- `docs/linkedin-job-search-prompt.md` (overwrite)

## Workflow

### Step 1 — Read inputs

Read all required and optional files listed above. If a required file is missing, stop and tell the user which file to create.

### Step 2 — Extract criteria from profile

Try to extract each field below from the profile content. Mark each one as **resolved** (confidently extracted) or **unclear** (missing, ambiguous, or contradictory):

| Field | Where it usually lives | What "resolved" looks like |
|---|---|---|
| target_roles | resume Summary, objective Target | Concrete role list, e.g. `AI Developer, ML Engineer, Data Scientist` |
| experience_level | resume years of experience + objective status | `Entry / 0-3 years` or similar concrete band |
| h1b_policy | objective visa status | Explicit `Required` or `Not needed` |
| target_count | additional-requirements, objective | A specific integer |
| country_location | objective | Specific countries, or `Any` |
| remote_preference | objective | `Remote` / `Hybrid` / `On-site` / `Any` |
| employment_type | objective, additional-requirements | `Full-time` / `Contract` / `Internship` (one or more) |
| posting_recency | additional-requirements | A number of days |
| industry_preference | objective, narrative | Industry list, or `Any` |
| salary_expectation | objective | Number, range, or `Not specified` |
| preferred_skills | resume Skills section | Concrete tech stack list |

**Important — never guess.** If you are not confident the profile clearly states a field, mark it as unclear.

### Step 3 — Build the question list

For every **unclear** field, prepare a multiple-choice question with sensible options derived from the profile context. **Every question must include at least one free-text "Other (specify)" option** so the user can override.

Defaults to use as the first option in each question:

| Field | Default suggested |
|---|---|
| target_count | `20` |
| posting_recency | `14 days` |
| employment_type | `Full-time only` |
| remote_preference | `Any` |
| country_location | inferred from resume's current location country, else `USA` |
| industry_preference | `Any` |
| salary_expectation | `Not specified` |

Always include a question to **confirm** these two fields even if the profile seems clear (they are too critical to get wrong):
1. H1B sponsorship policy
2. Experience level / seniority filter

### Step 4 — Ask the user, batched

Call `AskUserQuestion` **once** with all open questions in a single call. Do NOT ask one-by-one. The generated prompt is reused for weeks, so spending a minute up front to clarify is worth it.

After the user responds, lock every field's final value.

### Step 5 — Generate the prompt

1. Read `docs/linkedin-job-search-prompt.example.md`.
2. **Strip every `<!-- ... -->` HTML comment block.** The final prompt must contain ZERO HTML comments.
3. Replace each `[[PLACEHOLDER]]` with the resolved value:
   - `[[TARGET_COUNT]]`, `[[EXPERIENCE_LEVEL]]`, `[[H1B_POLICY]]`, `[[EMPLOYMENT_TYPE]]`, `[[POSTING_RECENCY]]`, `[[COUNTRY_LOCATION]]`, `[[REMOTE_POLICY]]`
   - `[[TARGET_ROLES]]`, `[[PREFERRED_SKILLS]]`, `[[INDUSTRY_PREFERENCE]]`, `[[COMPANY_STAGE]]`, `[[SALARY_EXPECTATION]]`
   - `[[RESUME_CONTENT]]` → full content of `profile/resume.md`
   - `[[OBJECTIVE_CONTENT]]` → full content of `profile/objective.md`
   - `[[NARRATIVE_CONTENT]]` → full content of `profile/narrative.md`, or `N/A` if missing/empty
   - `[[ADDITIONAL_REQUIREMENTS]]` → full content of `profile/job-search-additional-requirements.md`, or `N/A` if missing/empty
4. **Preserve the TSV header row in Chinese**, in the exact order shown in the example. This is a hard contract.
5. Write the result to `docs/linkedin-job-search-prompt.md` (overwrite).

### Step 6 — Report

Print a short summary, e.g.:

```
Generated docs/linkedin-job-search-prompt.md

Resolved from profile:
  - target_roles: AI Developer, ML Engineer
  - preferred_skills: Python, AWS, LLM/RAG
  - h1b_policy: Required (from objective)

Resolved from user answers:
  - target_count: 20
  - posting_recency: 14 days
  - experience_level: Entry / 0-3 years
```

Do NOT echo the contents of the generated prompt back to the user.

## The TSV Header Contract

The header row in the generated prompt MUST be exactly this string — 19 Chinese column names separated by single tab characters, in this exact order:

```
申请日期	发布日期	关注度	公司	岗位分类	具体岗位名称	申请状态	国家	是否远程	工作类型	是否Sponsor H1B	公司简介	岗位描述简介	岗位和简历匹配度简要分析	招聘广告链接	深度调研报告链接	来源	公司联系人	重要邮件链接记录
```

Do NOT translate to English. Do NOT reorder. Do NOT add or remove columns. The user's Google Sheets template depends on this exact header.

## Out of scope

- Do not modify `prompt_generator.py` or any `*.template.md` file.
- Do not generate prompts for Contact Finder or Cold Message (separate skills).
- Do not execute the generated prompt — the user runs it via Claude for Chrome.
