# Search Queries for Job Scraper

<!-- SETUP: Customize these queries based on your skills, target roles, and location -->

## Search Sites

Primary (freelance / contract marketplaces):
- **upwork.com** - freelance/contract Gen AI and Agentic AI project listings
- **toptal.com** - vetted freelance talent marketplace, Gen AI / AI engineering projects
- **freelancer.com** - freelance/contract project listings
- Google site-searches (`site:` filters) for "contract", "freelance", or "project-based" Gen AI roles on company career pages

Secondary (India job market, filtered to contract/freelance only):
- **linkedin.com/jobs** - LinkedIn job listings, filter to Contract/Temporary employment type (India / Pune / Remote)
- **naukri.com** - filter to contract/freelance listings only

Note: this profile is freelance/contract-only - exclude full-time/permanent postings from all sources regardless of company quality.

## Query Categories

Queries are grouped by priority. Each query should be combined with your location terms ("Pune", "Remote", "India") where the site supports it.

### Priority 1: Freelance Gen AI / Agentic AI Solution Architect & Consultant

These match your strongest and most desired freelance/contract direction.

```
site:upwork.com "Gen AI" OR "Agentic AI" architect OR consultant
site:toptal.com "Generative AI" OR "Agentic AI" freelance
site:linkedin.com/jobs "Gen AI" OR "Agentic AI" architect contract OR freelance Pune OR Remote
site:naukri.com "Gen AI" OR "Agentic AI" architect contract Pune OR Remote
```

### Priority 1b: Freelance AI Architect / Solution Architect (broader)

Broader architect-title net that doesn't require a "Gen AI" prefix - catches contract/freelance postings that use plain "AI Architect" or "Solution Architect" language but are genuinely AI-focused (matches your current "AI Solution Architect" title).

```
site:upwork.com "AI Architect" OR "Solution Architect" "Generative AI" OR LLM
site:linkedin.com/jobs "AI Architect" contract OR freelance Pune OR Remote
site:naukri.com "Solution Architect" "Generative AI" OR "Agentic AI" OR LLM contract Pune
```

### Priority 2: Freelance Gen AI Lead / Fractional Advisor

These match your domain expertise and leadership track, on a project/fractional basis.

```
site:upwork.com "Gen AI Lead" OR "fractional AI advisor" project
site:linkedin.com/jobs "Gen AI Lead" contract OR freelance India
site:naukri.com "Gen AI Lead" contract Pune
```

### Priority 3: Freelance AI Engineer (Gen AI / Agentic AI)

Explicit target alongside Architect/Lead - not just an adjacent/fallback category. Hands-on freelance engineering projects building Gen AI/agentic systems.

```
site:upwork.com "Gen AI Engineer" OR "AI/ML Engineer" "Generative AI" OR "Agentic AI" project
site:toptal.com "Gen AI Engineer" OR "AI Engineer" freelance
site:linkedin.com/jobs "Gen AI Engineer" contract OR freelance Pune OR Remote
site:naukri.com "AI Engineer" "Generative AI" OR "Agentic AI" OR RAG contract Pune
```

### Priority 4: Freelance AI Scientist / Applied AI Consultant (adjacent)

Adjacent freelance/project roles you could pivot into.

```
site:upwork.com "AI Scientist" OR "Applied AI" LLM project
site:naukri.com "AI Scientist" Agentic OR "Gen AI" contract Pune
site:linkedin.com/jobs "Applied AI" consultant contract India
```

### Priority 5: Broader Technical / Consulting Projects

Wider net for general freelance/contract technical work.

```
site:upwork.com "RAG" OR "LangGraph" OR "Agentic AI" developer project
site:freelancer.com "LangChain" OR "LangGraph" OR "CrewAI" project
site:linkedin.com/jobs "AI Consultant" healthcare OR pharma contract OR freelance India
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

Prioritize any company - startup, product-based, service-based, or consultancy - offering genuine freelance/contract/project-based Gen AI or Agentic AI work (per candidate's stated preference). Deprioritize employers with no genuine AI/tech focus, and exclude non-AI roles and full-time/permanent postings entirely (deal-breakers).

## Adapting Queries

If the user specifies a focus area, select queries from the matching category and also generate 2-3 custom queries for that focus. For example:
- "/scrape [focus_area]" -> relevant category queries + custom focus-specific queries
