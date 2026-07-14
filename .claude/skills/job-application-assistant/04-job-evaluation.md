# Job Evaluation Framework

<!-- SETUP: Skill match areas and career goals are personalized by running /setup -->

## Scoring Dimensions

Evaluate each job posting against these five dimensions:

### 1. Technical Skills Match (0-100)
How well do the required/preferred skills align with the candidate's capabilities?

| Score | Meaning |
|-------|---------|
| 80-100 | Core requirements are primary skills |
| 60-79 | Most requirements match, 1-2 gaps that are learnable |
| 40-59 | Partial match, significant upskilling needed |
| 0-39 | Fundamental mismatch |

**Strong match areas:** Agentic AI systems, Generative AI / LLM architecture, RAG, LangChain/LangGraph, CrewAI, LLM fine-tuning, prompt engineering, Python, AWS/Azure AI architecture, Claude/Anthropic and OpenAI SDKs, MCP
**Moderate match areas:** Classical ML/NLP outside LLMs, data engineering (Databricks), MLOps/DevOps depth, general software architecture
**Weak match areas:** Non-AI roles (deal-breaker, see below), pure people-management without technical ownership, roles centered on mechanical engineering (despite BE background - not a current focus)

### 2. Experience Match (0-100)
Does work history align with what they're looking for?

| Score | Meaning |
|-------|---------|
| 80-100 | Direct experience in the same domain and role type |
| 60-79 | Related experience, transferable skills clear |
| 40-59 | Adjacent experience, would need to make the case |
| 0-39 | Unrelated experience |

**Strong:** Gen AI / Agentic AI solution architecture and technical leadership, Gen AI Engineer / AI Engineer roles (hands-on, not just architect/lead titles), enterprise AI deployment for healthcare/pharma clients, LLM fine-tuning and applied research
**Moderate:** General enterprise software/cloud architecture, data platform engineering
**Entry-level:** N/A - 10 years of experience, target mid-to-senior Engineer roles and lead/architect-level roles alike (title band matters less than the work being genuinely Gen AI/Agentic AI)

### 3. Behavioral/Culture Fit (0-100)
Does the role and company culture match the behavioral profile?

| Score | Meaning |
|-------|---------|
| 80-100 | Culture strongly matches behavioral preferences |
| 60-79 | Mixed signals but mostly compatible |
| 40-59 | Some friction areas |
| 0-39 | Significant culture mismatch |

**Red flags to research:** Department disorganization, work dominated by maintenance over development, poor chemistry with leadership, culture mismatches. Check reviews, media coverage, LinkedIn connections, and network contacts for insider perspective.

### 4. Location & Logistics (Pass/Fail + Notes)
- Pune, India (hybrid) or fully remote: PASS
- Other India locations requiring relocation: FAIL (deal-breaker) unless remote
- Requires relocation outside India: FAIL (deal-breaker)
- Frequent international travel: FLAG (discuss with user)

### 4b. Employment Type (Pass/Fail - deal-breaker)
- Freelance, contract, project-based, or fractional/part-time engagement: PASS
- Full-time/permanent employment posting: FAIL (deal-breaker) - do not proceed with CV/cover letter creation regardless of how strong the other dimensions score
- Employment type unclear from posting: FLAG - ask the user or the employer contact before proceeding

### 5. Career Alignment & Motivation (0-100)
Does this role advance career goals and contain tasks that energize?

| Score | Meaning |
|-------|---------|
| 80-100 | Strongly aligned with career direction, clear growth path |
| 60-79 | Good role but only partially aligned with long-term goals |
| 40-59 | Decent job but doesn't build toward career goals |
| 0-39 | Dead end or backwards step |

**Career goals:**
- Build a portfolio of freelance/contract Gen AI & Agentic AI engagements - not seeking full-time employment
- Financial growth - target a rate equivalent to minimum INR 55 LPA fixed compensation, pro-rated for contract terms
- Access to good, technically meaningful projects and use cases rather than maintenance work
- Deepen hands-on technical work in Gen AI / Agentic AI rather than drift into pure people-management

**Company preference:** Prioritize any company (startup, product-based, service-based, or consultancy) offering genuine freelance/contract/project-based Gen AI or Agentic AI work. Deprioritize employers with no genuine AI/tech focus. Full-time-only postings are out of scope regardless of company quality.

**Motivation filter:** Evaluate not just whether you *can* do the tasks, but whether the tasks will *energize* you. Consider:
- Tasks that energize: architecting and building agentic AI / Gen AI systems, technically substantive projects and use cases, hands-on model/system work
- Tasks that drain: non-AI work, purely administrative or people-management work with no technical ownership
- Non-task factors: hybrid work flexibility, product-based or well-regarded service-based company culture, degree of technical autonomy

**Life situation alignment:** Consider personal constraints:
- **Security**: Targeting minimum INR 55 LPA fixed compensation
- **Flexibility**: Hybrid work mode based in Pune, India; open to fully remote roles
- **Professional development**: Prioritizes continued technical depth in Gen AI/Agentic AI over a pure management track

### 6. Salary Benchmark (Optional)

If the salary lookup tool is configured (`salary_data.json` exists), look up the company:
```
python salary_lookup.py "<Company Name>" --json
```

If a city is known from the posting, add `--city "<City>"` to narrow results.

Present findings as:
```
### Salary Benchmark
| Metric | Value |
|--------|-------|
| [Category] index | XX.X (+/-X.X% vs baseline) |
| Overall index | XX.X (+/-X.X% vs baseline) |
```

Interpret results relative to the baseline defined in the data file's metadata. For index-based data, higher typically means above-market compensation.

If the salary tool is not configured, skip this section.

## Output Format

Present the evaluation as:

```
## Job Fit Evaluation: [Role] at [Company]

| Dimension | Score | Notes |
|-----------|-------|-------|
| Employment Type | PASS/FAIL | [brief note] |
| Technical Skills | XX/100 | [brief note] |
| Experience Match | XX/100 | [brief note] |
| Behavioral Fit | XX/100 | [brief note] |
| Location | PASS/FAIL | [brief note] |
| Career Alignment | XX/100 | [brief note] |

**Overall Score: XX/100** (weighted average of scored dimensions)

### Verdict: [Strong Fit / Good Fit / Moderate Fit / Weak Fit / Poor Fit]

### Key Strengths for This Role
- [bullet points]

### Gaps to Address
- [bullet points]

### Recommendation
[1-2 sentences: apply/skip/apply with caveats]

### Company Research Checklist
- [ ] Checked company website (mission, values, recent news)
- [ ] Checked review sites (Glassdoor, Jobindex, etc.)
- [ ] Checked LinkedIn for team size, recent hires, connections
- [ ] Checked media for restructuring, growth, or workplace issues
- [ ] Identified network contacts who may know the team/manager
```

## Weighting
- Technical Skills: 30%
- Experience Match: 25%
- Behavioral Fit: 15%
- Career Alignment: 30%

(Location is pass/fail, not weighted)

## Thresholds
- **Strong Fit** (75+): Definitely apply, tailor everything
- **Good Fit** (60-74): Apply, address gaps in cover letter
- **Moderate Fit** (45-59): Consider carefully, discuss with user
- **Weak Fit** (30-44): Probably skip unless strategic reasons
- **Poor Fit** (<30): Skip

## Pre-Application: Call the Employer (Best Practice)

Before writing the application, consider whether the candidate should call the contact person listed in the posting. **Only call if there are substantive questions** - never call just to "be remembered."

### When to Suggest Calling
- The posting has unclear or ambiguous requirements
- It's unclear which competencies are essential vs. nice-to-have
- The role description is vague about day-to-day tasks
- There's a named contact person who invites questions

### Good Questions to Ask
- "What are the primary challenges in this role?"
- "How is time typically divided across the listed responsibilities?"
- "Which competencies are most critical for success in this position?"
- "What does success look like in the first 6-12 months?"

### Rules for the Call
- Prepare a 30-second "elevator pitch" about your background in case they ask
- The call's purpose is **gathering information**, not delivering a pitch
- Take notes - use what you learn to tailor the application
- Reference the conversation naturally in the cover letter ("After speaking with [name], I was especially drawn to...")
