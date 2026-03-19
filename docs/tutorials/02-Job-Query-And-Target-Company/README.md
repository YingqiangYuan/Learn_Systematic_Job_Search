# Building Your Job Search Strategy with AI

> This lesson teaches you how to use two AI slash commands to quickly generate a job search strategy: **what keywords to search** (Job Query) and **which companies to target** (Job Company). Let AI handle the research so you can focus on actually applying and preparing for interviews.

---

## Why You Need a Search Strategy

Most job seekers open LinkedIn, type "Software Engineer," and start scrolling through results one by one.

Here's the problem: **it's completely random.**

- You're probably missing keyword combinations that would surface better matches
- You're ignoring companies that don't post on LinkedIn or only post some roles there
- You're wasting time on the wrong platforms

A smarter approach: **spend 30 minutes planning your strategy before you start executing.**

Think of it like checking a map before a road trip. You need to know:
1. **What search terms** will find the best-matching jobs? How should you optimize queries for different platforms?
2. **Which companies** are worth applying to directly? Where are their careers pages?

These used to take hours of manual research. Now AI can do it in minutes.

---

## Prerequisites

This lesson assumes you've already done some groundwork:

**You know what you're looking for**
- You have a clear target role in mind (Data Scientist? Software Engineer? Product Manager?)
- You understand your strengths and selling points
- Your resume is polished and ready

**Your profile files are set up**

Create these files in the `./profile/` directory:
- [resume.md](./profile/resume.md) - Your resume (required)
- [objective.md](./profile/objective.md) - Your job search goals (required)
- [narrative.md](./profile/narrative.md) - Additional context about your situation (optional)

If you haven't prepared these yet, do that first.

---

## The Two Tools You'll Learn

This lesson covers two AI slash commands that handle the planning phase of your job search:

### `/job-query` — Generate Your Search Keyword Strategy

**What it does:**
- Analyzes your resume and job objectives
- Generates 5-10 optimized search query combinations
- Recommends platform-specific filters (LinkedIn, Indeed, Glassdoor, etc.)
- Outputs ready-to-use search terms you can copy and paste

**Output files:**
- [job/query.tsv](./job/query.tsv) — Search query list
- [job/filter.tsv](./job/filter.tsv) — Filter recommendations

### `/job-company` — Research Target Companies

**What it does:**
- Identifies target companies based on your background and industry preferences
- Searches the web for each company's official careers page
- Evaluates H1B sponsorship friendliness (if relevant to you)
- Outputs a company list with personalized descriptions

**Output files:**
- [job/company.tsv](./job/company.tsv) — Company list with careers page URLs and descriptions

---

## The Workflow

The process is straightforward:

```
Step 1: Run /job-query
        → Get search keywords + filter recommendations
        ↓
Step 2: Run /job-company
        → Get target company list + careers page links
        ↓
Step 3: Execute
        → Use keywords to search on job platforms
        → Apply directly on company websites
```

---

## Tool 1: `/job-query` — Search Keyword Strategy

### What Problem Does This Solve?

You might know you want a "Data Scientist" job, but do you know what to actually search for?

- "Data Scientist" vs "ML Engineer" vs "Applied Scientist" — which ones fit you?
- Should you add "Entry Level" or use "-Senior" to exclude senior roles?
- How does LinkedIn's search logic differ from Indeed's?

This tool thinks through these questions for you and generates a ready-to-use search strategy.

### The Three-Layer Query Approach

AI generates search queries at three different levels:

**Layer 1: Precision Match (High Relevance)**
- Directly targets your goal position
- Format: `"Data Scientist" Entry Level`
- Characteristic: Fewer results but highly relevant

**Layer 2: Skill Combinations (Medium Coverage)**
- Your core skills + job type
- Format: `Python Machine Learning Engineer`
- Characteristic: Catches similar roles with different titles

**Layer 3: Broad Search (Maximum Coverage)**
- Single skill or domain keywords
- Format: `NLP` or `FinTech Data`
- Characteristic: May uncover unexpected opportunities

### How to Use It

Run this in Claude Code:

```
/job-query
```

AI will:
1. Read your files from the `profile/` directory
2. Analyze your background and extract key information
3. Generate search queries and filter recommendations
4. Ask you to confirm or adjust
5. Output to [job/query.tsv](./job/query.tsv) and [job/filter.tsv](./job/filter.tsv)

### Example Output

**`job/query.tsv`** — Search query list:

```
query                                    layer   platform   description
"Data Scientist" Entry Level             L1      All        Exact match for target role
"Machine Learning Engineer" -Senior      L1      All        Excludes senior positions
Python ML NLP Engineer                   L2      LinkedIn   Skill combination coverage
Applied Scientist                        L2      All        Alternative job title
FinTech Data                             L3      All        Industry + domain broad search
```

**`job/filter.tsv`** — Filter recommendations:

```
filter_type          value                platform    description
Experience Level     Entry/Associate      All         Matches your experience
Date Posted          Past Week            All         Focus on fresh postings
Job Type             Full-time            All         Excludes internships/part-time
Easy Apply           Consider both        LinkedIn    Easy Apply is competitive but high volume
```

### What's Next

Take your generated queries and search across platforms:
- Open LinkedIn Jobs, enter your Layer 1 queries
- Apply the recommended filters
- Save interesting positions
- Expand coverage with Layer 2 and Layer 3 queries

---

## Tool 2: `/job-company` — Target Company Research

### What Problem Does This Solve?

Beyond searching on job boards, there's another strategy: **apply directly on company websites.**

Why bother?
- Some companies don't post on LinkedIn, or only post a fraction of their openings
- Direct applications may get more attention (shows you did your homework)
- You can discover "hidden" roles not listed elsewhere

The challenge: How do you know which companies to target? And where's each company's careers page?

This tool solves both problems.

### How AI Determines Target Companies

AI filters companies across several dimensions based on your profile:

**Company Type Distribution**
- Big Tech (FAANG-level) — Resources, brand recognition
- Well-known unicorns — Fast growth, lots of opportunity
- Traditional industry tech departments — Stability, less competition
- Solid startups (backed by reputable VCs) — Learning opportunities, rapid growth

**Industry Matching**
- Prioritizes your preferred industries
- Covers industries you're open to

**Visa Friendliness**
- If you need H1B sponsorship, prioritizes companies with a track record
- AI references data sources like h1bdata.info

### How to Use It

Run this in Claude Code:

```
/job-company
```

AI will:
1. Read your profile and search strategy (if you've already run `/job-query`)
2. Analyze and determine a target company list
3. Ask you to confirm or adjust
4. Search the web for each company's careers page
5. Generate personalized descriptions
6. Output to [job/company.tsv](./job/company.tsv)

### Example Output

**`job/company.tsv`**:

```
company      career_url                              industry    size        h1b_friendly  description
Google       https://careers.google.com              Tech        Enterprise  Yes           Search/Cloud/AI giant; extensive Data/ML roles; strong H1B track record
Stripe       https://stripe.com/jobs                 FinTech     Unicorn     Yes           Payment infrastructure; Data team handles fraud/growth; active sponsor
Bloomberg    https://careers.bloomberg.com           FinTech     Enterprise  Yes           Financial data services; NYC HQ; many Quant/Data roles
Datadog      https://careers.datadoghq.com           DevOps      Unicorn     Likely        Monitoring platform; ML for anomaly detection; public company
```

### H1B Friendliness Criteria

- `Yes` — Many recent H1B applications on record, or website explicitly states support
- `Likely` — Some H1B records but fewer, or industry norm is to sponsor
- `No` — Explicitly doesn't sponsor, or zero H1B applications on record
- `Unknown` — Cannot confirm

### What's Next

With your generated company list:
1. Visit each careers page link
2. Search for matching positions on each company's website
3. Apply directly

---

## File Structure

```
project/
├── profile/                 # Your personal info (you prepare these)
│   ├── resume.md            # Your resume (required)
│   ├── objective.md         # Job search goals (required)
│   └── narrative.md         # Additional context (optional)
│
├── job/                     # AI-generated outputs
│   ├── query.tsv            # Search query list
│   ├── filter.tsv           # Filter recommendations
│   └── company.tsv          # Target company list
│
└── .claude/skills/          # AI tool definitions
    ├── job-query/           # /job-query command
    └── job-company/         # /job-company command
```

---

## FAQ

### Why three layers of search queries?

Different layers solve different problems:
- **Layer 1** ensures precision — finds the best matches
- **Layer 2** expands coverage — catches similar roles with different titles
- **Layer 3** prevents blind spots — discovers unexpected opportunities

Using only Layer 1 means you'll miss opportunities. Using only Layer 3 means you'll drown in irrelevant results.

### Why apply directly on company websites?

Three reasons:
1. **More comprehensive** — Some roles are only on the company site
2. **More attention** — Shows you specifically researched this company
3. **Less competition** — Hot LinkedIn postings can have thousands of applicants

### Will AI find outdated careers page links?

It's possible. AI tries to verify links work, but websites change. Quick-check each link before using it.

### Can I add or exclude specific companies?

Yes. When you run `/job-company`, AI first shows you the proposed company list. You can request additions or exclusions before it starts searching.

---

## Mentor's Note

### Why This Matters

Job searching is fundamentally a matching problem: you need to find opportunities that align with your background, goals, and preferences.

But matching requires **coverage** — you have to know what options exist before you can filter for the best ones.

Most job seekers don't struggle from lack of effort. They struggle from **tunnel vision**:
- Only searching a handful of keywords
- Only using LinkedIn
- Only knowing about a few famous companies

The two tools in this lesson are designed to **expand your field of view**:
- `/job-query` helps you discover more search keywords you should be using
- `/job-company` helps you discover more companies worth applying to

**Key insights:**
- Your search strategy isn't static — adjust it based on market feedback
- Don't rely solely on LinkedIn — applying directly to company sites is an underrated strategy
- AI excels at coverage and efficiency — the final judgment and decisions are still yours

### What's Next

After completing this lesson, you should have:
1. A set of search keywords ready to use
2. A target company list with careers page links

From here, you can:
- Start searching across platforms
- Apply directly on company websites
- Refine your strategy based on application feedback

Job searching is an iterative process. This lesson gives you a starting point, not an endpoint.

Good luck.

---

## Quick Reference

**Slash Commands:**
- `/job-query` — Generate search keywords and filter recommendations
- `/job-company` — Research target companies and careers pages

**Input Files (you prepare):**
- [profile/resume.md](./profile/resume.md) — Your resume
- [profile/objective.md](./profile/objective.md) — Job search goals
- [profile/narrative.md](./profile/narrative.md) — Additional context (optional)

**Output Files (AI generates):**
- [job/query.tsv](./job/query.tsv) — Search query list
- [job/filter.tsv](./job/filter.tsv) — Filter recommendations
- [job/company.tsv](./job/company.tsv) — Target company list
