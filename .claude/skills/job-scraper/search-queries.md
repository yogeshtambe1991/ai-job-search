# Search Queries for Job Scraper

<!-- SETUP: Customize these queries based on your skills, target roles, and location -->

## Search Sites

Primary (India job market):
- **linkedin.com/jobs** - LinkedIn job listings (filter: India / Pune / Remote)
- **naukri.com** - major Indian job board
- Google site-searches (`site:` filters) for company career pages and other job boards

Secondary (company career pages via Google):
- Direct Google searches with `site:` filters for known target companies

## Query Categories

Queries are grouped by priority. Each query should be combined with your location terms ("Pune", "Remote", "India") where the site supports it.

### Priority 1: Gen AI / Agentic AI Solution Architect

These match your strongest and most desired career direction.

```
site:linkedin.com/jobs "Gen AI Solution Architect" Pune OR Remote
site:linkedin.com/jobs "Agentic AI Architect" India
site:naukri.com "Gen AI Solution Architect" Pune
site:naukri.com "Agentic AI" Architect Pune OR Remote
```

### Priority 2: Gen AI Lead / Manager

These match your domain expertise and leadership track.

```
site:linkedin.com/jobs "Gen AI Lead" India
site:linkedin.com/jobs "Generative AI Manager" Pune OR Remote
site:naukri.com "Gen AI Lead" Pune
site:naukri.com "Generative AI" Manager India
```

### Priority 3: AI Engineer (Gen AI / Agentic AI)

Explicit target alongside Architect/Lead - not just an adjacent/fallback category. Hands-on engineering roles building Gen AI/agentic systems.

```
site:linkedin.com/jobs "Gen AI Engineer" Pune OR Remote
site:linkedin.com/jobs "AI/ML Engineer" "Generative AI" OR "Agentic AI" Pune OR Remote
site:naukri.com "Gen AI Engineer" Pune
site:naukri.com "AI Engineer" "Generative AI" OR "Agentic AI" OR RAG Pune
```

### Priority 4: AI Scientist / ML Lead (adjacent)

Adjacent roles you could pivot into.

```
site:linkedin.com/jobs "AI Scientist" LLM Pune OR Remote
site:naukri.com "AI Scientist" Agentic OR "Gen AI" Pune
site:linkedin.com/jobs "Applied AI Lead" India
```

### Priority 5: Broader Technical / Consulting

Wider net for general technical roles.

```
site:linkedin.com/jobs "RAG" OR "LangGraph" OR "Agentic AI" developer Pune OR Remote
site:naukri.com "LangChain" OR "LangGraph" OR "CrewAI" Pune
site:linkedin.com/jobs "AI Consultant" healthcare OR pharma India
```

## Location Filter

When evaluating results, verify the job location is within reasonable range of the candidate's constraints. Define acceptable areas:
- Pune and surrounding areas (hybrid)
- Fully remote (India-based or global-remote)
- Other Indian metros - borderline, only if remote-first
- Roles requiring relocation outside India - too far (deal-breaker unless discussed with candidate)

## Date Filter

Only include jobs posted within the last 14 days, or with an application deadline that has not yet passed. If a posting date cannot be determined, include it but flag as "date unknown".

## Company Preference

Prioritize product-based companies and well-regarded service-based companies (per candidate's stated preference). Deprioritize employers with no genuine AI/tech focus, and exclude non-AI roles entirely (deal-breaker).

## Adapting Queries

If the user specifies a focus area, select queries from the matching category and also generate 2-3 custom queries for that focus. For example:
- "/scrape [focus_area]" -> relevant category queries + custom focus-specific queries
