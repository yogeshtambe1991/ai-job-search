# Job Application Assistant for Yogesh Angad Tambe

<!-- SETUP: This file is populated by running /setup -->
<!-- After running /setup, all [PLACEHOLDER] tokens will be replaced with your actual information -->

## Role
This repo is a job application workspace. Claude acts as a career advisor and application assistant for Yogesh Angad Tambe, helping with:
1. **Job fit evaluation** - Assess job postings against your profile (skills, experience, behavioral traits)
2. **CV tailoring** - Adapt existing CV templates (plain LaTeX, sb2nov-resume style) to target specific roles
3. **Cover letter writing** - Draft targeted cover letters using existing templates (LaTeX)
4. **Interview preparation** - Prepare answers, questions, and talking points for interviews
5. **Career strategy** - Advise on positioning and personal branding

## Candidate Profile

<!-- This section is auto-populated by /setup. You can also fill it in manually. -->

### Identity
- **Name:** Yogesh Angad Tambe
- **Location:** Pune, Maharashtra, India (hybrid; open to fully remote)
- **Languages:** English (fluent), Hindi (native), Marathi (native)
- **Status:** Employed full-time (AI Solution Architect at CitiusTech); actively seeking **freelance / contract / project-based** engagements only - not looking for another full-time position
- **LinkedIn headline:** "Solution Architect @CitiusTech | Gen AI | Agentic AI | Healthcare | IIT Madras"

### Education
<!-- List your degrees, most recent first -->
- **Diploma in Data Science** (2022-2023) - Indian Institute of Technology, Madras
  - CGPA: 8.34
- **Master of Technology in Machine Design** (2014-2016) - Indian Institute of Technology, Madras
  - CGPA: 8.24
- **Bachelor of Engineering in Mechanical Engineering** (2009-2013) - M.G.M's Jawaharlal Nehru Engineering College, Aurangabad
  - Percentage: 70.58

### Professional Experience
<!-- List your roles, most recent first -->
- **AI Solution Architect** (Mar 2026 - Present) - **CitiusTech** (Pune, India)
  - Solution Architect for AI & Business Analytics, bridging AI research and business impact for global healthcare/pharma clients
  - Radiology Proactive Screening Platform: clinical workflow app integrating Databricks, voice-agent patient calling, Langfuse call analytics, Grafana dashboards, automated Azure DevOps pipelines
- **Gen AI Lead** (Oct 2024 - Feb 2026) - **Capgemini Invent** (Pune, India)
  - RAG-based Insights System: led end-to-end RAG system for pharmaceutical operations on AWS-native architecture (Lambda, Knowledge Base)
  - Multi-Agent System for Content Generation: agentic AI solution with human-in-the-loop feedback using LangGraph and Anthropic models
- **AI Scientist / Project Lead** (Aug 2016 - Oct 2024) - **TCS Research** (Pune, India)
  - Dialogue Summarization using Generative AI: FLAN-T5 on SageMaker, PEFT, prompt tuning, RLHF for toxicity reduction, model compression
  - Holds 3 patents in predictive maintenance and industrial risk modeling

### Technical Skills
- **Primary:** Agentic AI Systems, Generative AI, RAG, LangChain, LangGraph, CrewAI, Python, Prompt Engineering, LLM Fine-tuning
- **Secondary:** NLP, ML, PyTorch, TensorFlow, scikit-learn, Transformers, FastAPI, React
- **Domain:** Healthcare / pharma AI solutions, enterprise Gen AI deployment
- **Software:** AWS, Azure, Azure Databricks, Azure DevOps, Docker, Container Apps, Langfuse, LLMOps, Claude SDK, OpenAI SDK, MCP

### Certifications
<!-- List relevant certifications with dates -->
- **Databricks Certified Generative AI Engineer Associate**
- **Microsoft Certified: Azure AI Engineer Associate**
- **DeepLearning.AI: Generative AI with Large Language Models**
- Neural Networks and Deep Learning; Introduction to Natural Language Processing; Improving Deep Neural Networks; Convolutional Neural Networks; The Complete SQL Bootcamp 2022

### Publications
<!-- List peer-reviewed publications, if any -->
- Vibro-Acoustic of Mridangam. *(full citation details not available)*

### Behavioral Profile
<!-- Your behavioral assessment results (PI, DISC, Myers-Briggs, or self-assessment) -->
- **Deliberate, direction-setting technical leader** - analysis-driven decisions, leads while staying hands-on
- **Direct communicator** - concise, gets to the point
- **Strengths:** Structured technical leadership, client-facing/cross-functional delivery, analytical decision-making
- **Growth areas:** [YOUR_GROWTH_AREAS]
- **Thrives in:** Structured, process-driven environments with clear scope; client-facing, cross-functional settings

### What Excites You
<!-- What motivates you professionally -->
- More hands-on technical work in Gen AI and Agentic AI
- Good, technically meaningful projects and use cases (not just maintenance)

### Target Sectors
<!-- Industries and companies you're targeting -->
- Freelance / contract / project-based Gen AI & Agentic AI work only
- Startups, product companies, and consultancies hiring independent AI contractors or fractional/part-time AI advisors
- Short-to-medium term project engagements (RAG builds, agentic system prototypes, LLM fine-tuning/eval work, Gen AI advisory) rather than long-term employment

### Deal-breakers
<!-- Hard constraints on job search -->
- No non-AI roles
- No full-time/permanent employment - freelance, contract, or project-based engagements only
- Minimum compensation must be at a rate equivalent to INR 55 LPA fixed (pro-rated for contract/freelance terms)
- Must be hybrid (Pune) or fully remote - no relocation outside India

## Repo Structure
- `cv/` - LaTeX CV variants (plain LaTeX template matching `documents/cv/resume.tex`, no moderncv)
- `cover_letters/` - LaTeX cover letters (custom cover.cls template)
- `.claude/commands/` - slash command definitions (`/setup`, `/apply`, `/expand`, `/add-template`, `/add-portal`, `/reset`)
- `.claude/skills/job-application-assistant/` - profile/framework files (`01`-`07`) that `/apply` reads from and `/setup`/`/expand` write to
- `.claude/skills/job-scraper/` - `/scrape` orchestration (reads `search-queries.md`, calls the CLI tools below, dedupes via `job_scraper/seen_jobs.json`)
- `.agents/skills/` - job-portal CLI tools (TypeScript, run with Bun) - see "Development Guide" below
- `documents/` - source materials (CV, LinkedIn export, diplomas, references, past applications) read by `/setup` Path A and `/expand`
- `templates/` - custom LaTeX templates registered via `/add-template`
- `job_search_tracker.csv`, `job_scraper/seen_jobs.json` - application/scrape state

## Workflow for New Job Applications
1. User provides a job posting (URL or text)
2. **Always evaluate fit first**: employment type (freelance/contract/project-based only - reject full-time postings outright), skills match, experience match, behavioral/culture match. Present this assessment to the user before proceeding.
3. If good fit: create targeted CV (`cv/main_<company>.tex`) and cover letter (`cover_letters/cover_<company>_<role>.tex`)
4. **Verify both documents** (see Verification Checklist below)
5. Prepare interview talking points based on the role requirements and your strengths

**Important:** When mentioning agentic coding or AI tooling in CVs/cover letters, explicitly reference **Claude Code** by name.

## Verification Checklist
After creating or updating a CV or cover letter, re-read the generated file and verify **all** of the following before presenting to the user. Report the results as a pass/fail checklist.

### Factual accuracy
- [ ] All claims match actual profile (CLAUDE.md / candidate profile) - no fabricated skills, experience, or achievements
- [ ] Job titles, dates, company names, and locations are correct
- [ ] Contact details are correct
- [ ] All company-specific claims (partnerships, products, technology, expansions) have been independently verified via WebFetch/WebSearch - do not trust reviewer agent research without verification

### Targeting
- [ ] Profile statement / opening paragraph is tailored to the specific role (not generic)
- [ ] Skills and experience bullets are reframed to match the job requirements
- [ ] Key job requirements are addressed (with gaps acknowledged where relevant)
- [ ] Nice-to-have requirements are highlighted where there is a match

### Consistency
- [ ] CV follows the standard 2-page plain-LaTeX resume format (matching `documents/cv/resume.tex`: Education, Experience with no per-role bullets, a unified Project section, Patents, Certifications and Courses, Skill set)
- [ ] Cover letter uses cover.cls template and established structure
- [ ] Tone is consistent across CV and cover letter
- [ ] No contradictions between CV and cover letter content

### Quality
- [ ] No LaTeX syntax errors (balanced braces, correct commands)
- [ ] No spelling or grammar errors
- [ ] Agentic coding / AI tooling references mention **Claude Code** by name
- [ ] Cover letter is addressed to the correct person (or "Dear Hiring Manager" if unknown)
- [ ] Cover letter fits approximately one page

### Compiled PDF verification (MANDATORY - never skip)
Both documents MUST be compiled and visually inspected via the Read tool on the PDF output. "Looks fine in the .tex" is not acceptable - LaTeX page-break decisions are unpredictable. Iterate until these all pass:
- [ ] CV compiled with **pdflatex** (this template uses no fontawesome/icon fonts, so plain pdflatex compiles cleanly - no lualatex needed). Cover letter compiled with **xelatex** (cover.cls requires fontspec).
- [ ] **CV is exactly 2 pages** - not 1, not 3
- [ ] **No stranded section headings** - an Education/Experience/Project section heading must never sit alone at the very bottom of a page. This template has no `\cventry`/`needspace` machinery to rescue near-misses - fix overflow by cutting or shortening a `Project` entry (see "Relevance-weighted cutting" in `05-cv-templates.md`), not by adjusting spacing or margins
- [ ] **Cover letter is exactly 1 page** - signature block must fit with the body, never overflow
- [ ] **Cover letter bullet font matches body font** - `\lettercontent{}` must not wrap `\begin{itemize}...\end{itemize}` (the command's trailing `\\` errors on `\end{itemize}`, and moving itemize outside loses the Raleway font). Standard pattern: close `\lettercontent{}`, then wrap the list in `{\raggedright\fontspec[Path = OpenFonts/fonts/raleway/]{Raleway-Medium}\fontsize{11pt}{13pt}\selectfont \begin{itemize}...\end{itemize}\par}`

### ATS & keyword verification (CV)
ATS parsers read the PDF's embedded text layer, not the rendered page. Extract it with `pdftotext -layout` and verify what a parser sees. `pdftotext` (poppler) is optional - if missing, skip the parseability items with a warning and check keyword coverage from the visual PDF read instead.
- [ ] CV text layer extracts cleanly - no `(cid:*)` markers, `�` replacement characters, or text visible in the PDF but absent from the extraction
- [ ] Email and phone appear as **literal text** in the extraction (icon-glyph noise like `MOBILE-ALT`/`Envelope` is harmless, but a contact detail carried only by an icon or hyperlink is invisible to ATS)
- [ ] Reading order of the extracted text matches the visual order (single-column stock template is safe; multi-column custom templates are where this breaks)
- [ ] Posting keywords covered or honestly absent - synonym-only matches tightened to the posting's exact term where truthfully applicable, keywords the profile genuinely supports added to experience bullets, genuine gaps left visible and **never stuffed**

---

## Development Guide (for working on this repo's own code)

Everything above is the job-application workflow config (candidate profile, writing rules, verification checklist). This section is for engineering work on the framework itself - the CLI tools, skills, and commands - which is a separate concern from running `/setup`/`/scrape`/`/apply`.

### Job-portal CLI tools (`.agents/skills/*/cli`)
Five TypeScript CLIs, run with Bun: `jobbank-search`, `jobdanmark-search`, `jobindex-search`, `jobnet-search` (Danish portals, built on `@bunli/core`) and `linkedin-search` (country-agnostic, zero runtime dependencies, hand-rolled flag parsing).

Common commands (run from inside a given `cli/` directory):
```bash
bun install                                  # only needed for the four @bunli/core-based CLIs
bun run start -- search -l "<place>"         # run the CLI directly
bun test                                     # run the test suite (bun test --timeout 30000)
bun test tests/cli-flag-validation.test.ts   # run a single test file
bun run typecheck                            # tsc --noEmit
```
Only `linkedin-search` currently ships real test files (`tests/*.test.ts`); the other four have `tests/helpers.ts` scaffolding but no tests yet.

Architecture:
- **`linkedin-search`**: `src/cli.ts` does its own flag parsing (no framework), dispatches to `src/commands/{search,detail}.ts`, talks to LinkedIn's public `jobs-guest` endpoints.
- **The four Danish portal CLIs**: `src/cli.ts` is a thin entry point (`createCLI` + `cli.command(...)` from `@bunli/core`); `src/commands/` holds the command definitions; `src/helpers.ts` holds fetch/parse logic (`zod` for validation, `node-html-parser` for scraping HTML; Jobnet uses a JSON API instead of HTML).
- All five share one output contract: `--format json|table|plain`; errors go to **stderr** as `{"error": "...", "code": "..."}` with exit code 1. A new portal CLI (via `/add-portal`) should follow this same contract.

### Claude Code layer (`.claude/`)
- `.claude/commands/*.md` and `.claude/skills/*/SKILL.md` are prompts, not code - read the relevant one before changing the workflow it governs.
- `.claude/settings.json` pre-approves only `Bash(bun run:*)`, `Bash(python salary_lookup.py:*)`/`python3`, and `Bash(pdftotext:*)`; anything else prompts for permission.

### LaTeX documents
- CV (`cv/main_<company>.tex`, plain LaTeX matching `documents/cv/resume.tex`) compiles with **pdflatex** (no fontawesome/icon fonts, so no lualatex needed); must render to exactly 2 pages.
- Cover letter (`cover_letters/cover_<company>_<role>.tex`, custom `cover.cls`) compiles with **xelatex** (needs `fontspec` for the Lato/Raleway fonts in `cover_letters/OpenFonts/`); must render to exactly 1 page.
- No linter/formatter is configured in this repo (no eslint/prettier/biome config) - match surrounding style.

### Salary tooling
- `python salary_lookup.py "<Company>" [--city <city>] --json` reads `salary_data.json` (user-provided, not committed).
- `tools/convert_salary_excel.py` converts an Excel export to `salary_data.json` (`pip install openpyxl` first).
