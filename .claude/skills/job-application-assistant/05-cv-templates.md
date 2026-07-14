# CV Templates and Tailoring Guide

<!-- SETUP: Profile statements and section ordering are personalized by running /setup -->

## Template: Plain LaTeX (sb2nov-style resume)

All CVs use a plain LaTeX `article` class template (no `moderncv`), matching the candidate's
originally-attached resume structure. There is no profile statement, no "Core Competencies"
section, and no photo/contact-icon header - just a compact two-line header, followed by
Education, Experience (title/company/dates only, **no bullets**), a unified **Project** section
holding all accomplishment narratives, Patents, Certifications and Courses, and Skill set.

**Output file:** `cv/main_<company>.tex`
**Compile with:** **pdflatex**. This template uses no icon/symbol fonts (no fontawesome), so it
does not hit the fontawesome5 font-expansion errors that affect the moderncv-based cover letter
template elsewhere in this repo - plain pdflatex compiles it cleanly on MiKTeX/TeX Live.
**Master reference:** `cv/main_example.tex` (comprehensive CV with all competencies, experience,
and achievements - use as source when building targeted CVs)

### Compile command

```bash
cd cv && pdflatex -interaction=nonstopmode main_<company>.tex
```

Expected output: `Output written on main_<company>.pdf (2 pages, ...)`. Any page count other than 2
is a failure that must be fixed before presenting to the user.

## Document Structure

```latex
\documentclass[letterpaper,12pt]{article}

\usepackage{latexsym}
\usepackage[empty]{fullpage}
\usepackage{titlesec}
\usepackage{marvosym}
\usepackage[usenames,dvipsnames]{color}
\usepackage{verbatim}
\usepackage{enumitem}
\usepackage[pdftex]{hyperref}
\usepackage{fancyhdr}

\pagestyle{fancy}
\fancyhf{}
\fancyfoot{}
\renewcommand{\headrulewidth}{0pt}
\renewcommand{\footrulewidth}{0pt}

\addtolength{\oddsidemargin}{-0.375in}
\addtolength{\evensidemargin}{-0.375in}
\addtolength{\textwidth}{1in}
\addtolength{\topmargin}{-.5in}
\addtolength{\textheight}{1.0in}

\urlstyle{same}
\raggedbottom
\raggedright
\setlength{\tabcolsep}{0in}

\titleformat{\section}{
  \vspace{-4pt}\scshape\raggedright\large
}{}{0em}{}[\color{black}\titlerule \vspace{-5pt}]

% Custom commands - do not rename, all section bodies below depend on these
\newcommand{\resumeItem}[2]{
  \item\small{\textbf{#1}{: #2 \vspace{-2pt}}}
}
\newcommand{\resumeSubheading}[4]{
  \vspace{-1pt}\item
    \begin{tabular*}{0.97\textwidth}{l@{\extracolsep{\fill}}r}
      \textbf{#1} & #2 \\
      \textit{\small#3} & \textit{\small #4} \\
    \end{tabular*}\vspace{-5pt}
}
\newcommand{\resumeSubItem}[2]{\resumeItem{#1}{#2}\vspace{-4pt}}
\renewcommand{\labelitemii}{$\circ$}
\newcommand{\resumeSubHeadingListStart}{\begin{itemize}[leftmargin=*]}
\newcommand{\resumeSubHeadingListEnd}{\end{itemize}}
\newcommand{\resumeItemListStart}{\begin{itemize}}
\newcommand{\resumeItemListEnd}{\end{itemize}\vspace{-5pt}}

\begin{document}

%----------HEADING-----------------
\begin{tabular*}{\textwidth}{l@{\extracolsep{\fill}}r}
  {\Large [YOUR_NAME]} & Email : [YOUR_EMAIL]\\
  {[YOUR_LINKEDIN_URL]} & Mobile : [YOUR_PHONE] \\
\end{tabular*}

% 1. Education
% 2. Experience (title/company/dates only - NO bullets here)
% 3. Project (all accomplishment narratives live here, not under Experience)
% 4. Patents (if applicable)
% 5. Certifications and Courses
% 6. Skill set

\end{document}
```

### The header has no `\section` and no icons

Unlike moderncv-based templates, contact info is a plain two-row `tabular*` above the first
`\section`. Do not add `fontawesome`/`marvosym` icons here - the whole point of this template is
that contact details are literal printed text, which is also why it passes ATS extraction
cleanly without any icon-glyph noise to filter out.

### Do not add per-role bullets under Experience

This is the single most important structural rule for this template, and it is a deliberate
choice, not an oversight: `\resumeSubheading` in the Experience section takes exactly four
arguments (company, location, title, dates) and renders **no bullet list**. All accomplishment
narratives - the "what did you actually do and what was the impact" content that would normally
live under each role - are consolidated into one shared `Project` section using `\resumeItem`
instead. Do not restructure this to add bullets under `\resumeSubheading` entries; that changes
the template's structure, which the candidate specifically wants preserved.

### Spacing

The custom commands (`\resumeItem`, `\resumeSubheading`, `\resumeSubItem`) already carry their
own `\vspace{-Npt}` for compact, consistent spacing. Do not add extra `\vspace` between
`\resumeSubHeadingListStart`/`\resumeSubHeadingListEnd` items - the negative vspace baked into
each command already produces the tight, uniform look of the original template. Adding more
spacing here fights the design rather than improving it.

## Section-by-Section Tailoring

### Education
- Always include all three degrees (`\resumeSubheading`), reverse chronological is not required
  here - the original resume lists M.Tech, then Diploma, then B.E. Keep that order unless a
  target role specifically benefits from foregrounding the Diploma in Data Science first.

### Experience
- Company, location, title, and dates only. Do **not** add bullets here for a specific posting -
  reframing per role happens by adjusting which `Project` entries you keep, expand, or reorder
  (see below), not by adding role-level bullets.

### Project (the primary tailoring lever)
This section carries all the weight that "Professional Experience bullets" would carry in a
bullet-per-role template. Tailor a posting by:
- **Reordering** `\resumeItem` entries so the project most relevant to this posting's keywords
  comes first.
- **Reframing** the wording of each `\resumeItem` body to surface terms from the posting (without
  fabricating anything not in `01-candidate-profile.md`).
- **Cutting** the lowest-relevance project entry first if the CV overflows 2 pages (see
  "Relevance-weighted cutting" below) - do not cut Education or Experience rows to fix overflow;
  Project entries are the correct lever since they carry the most text per entry.
- Do not invent new project entries - stick to the four documented in
  `01-candidate-profile.md` (RAG-based Insights System, Radiology Proactive Screening Platform,
  Multi-Agent System for Content Generation, Dialogue Summarization using Generative AI), and
  reframe within them.

### Patents
- Keep as-is; these are a small, factual list and rarely need tailoring per posting.

### Certifications and Courses
- Two `\resumeSubItem` rows (Certifications, Courses). Reorder items within a row to put the
  most posting-relevant certification/course first if the list is long enough that skimming
  order matters.

### Skill set
- Five `\resumeSubItem` rows (Technical Skills, Frameworks, Cloud/Platforms, DevOps, Libraries).
  Reorder items **within** a row to front-load posting keywords - do not reorder or rename the
  rows themselves, and do not add skills the profile does not support.

## Compile-and-Inspect Loop (MANDATORY)

After writing the CV and before presenting to the user, always compile and visually inspect the
PDF. Iterate until the layout is clean. Workflow:

1. Run `pdflatex -interaction=nonstopmode main_<company>.tex`
2. Check the output page count: must be exactly 2
3. Read the PDF via the Read tool and visually inspect both pages
4. Check for **orphaned entries**: a `\resumeSubheading` line (Education or Experience) must
   never sit alone at the bottom of page 1 with nothing following it on the same page - this
   template's tight `itemize`-based lists rarely orphan mid-entry the way `moderncv`'s
   `\cventry` can, but a section heading stranded alone at the very bottom of page 1 still reads
   badly.

### Fixing common page-break problems

**Problem: content overflows to page 3, or a section heading is stranded at the bottom of page 1**
This template has no `\cventry`/`needspace` machinery - the fix is content-level, not spacing
hacks. Cut or shorten a `Project` entry per "Relevance-weighted cutting" below. Do not reduce the
margin/geometry adjustments in the preamble to force a fit.

**Problem: page 2 is nearly empty (common with this template's natural balance)**
The original resume itself compiles with page 2 holding only "Certifications and Courses" and
"Skill set", leaving significant white space. For a tailored, posting-specific CV this reads as
thin rather than intentional. Expand the highest-relevance `Project` entry with another sentence
of concrete detail (metrics, tools, scale) drawn honestly from `01-candidate-profile.md`, rather
than leaving page 2 sparse.

## ATS Parseability

Most employers run CVs through an ATS before a human sees them, and the ATS reads the PDF's
embedded **text layer**, not the rendered page. This template's header prints email and phone as
plain text next to plain-text labels ("Email :", "Mobile :") with no icon fonts at all, so it is
naturally more ATS-clean than an icon-based header - there is no glyph-name noise to filter out
in the extraction. After the layout passes the compile-and-inspect loop, verify the text layer:

```bash
cd cv && pdftotext -layout main_<company>.pdf main_<company>.txt
```

`pdftotext` comes from [poppler](https://poppler.freedesktop.org/), not the TeX distribution - it
is an **optional** dependency. If it is not installed, skip the mechanical check with a warning
and rely on the visual PDF read for keyword coverage.

What to check in the extraction:

- **Contact details as literal text.** Confirm the email and phone number extract verbatim next
  to their "Email :" / "Mobile :" labels.
- **No garbled output.** `(cid:NNN)` markers or `�` characters mean a font is embedded without a
  Unicode mapping - unlikely with this template's plain Computer Modern fonts, but still worth
  checking, especially around en-dashes (`--`) in date ranges.
- **Reading order.** This template is strictly single-column and top-to-bottom, so extraction
  order should always match visual order. If it does not, something in the tabular header or a
  `\resumeSubheading` row is misconfigured.
- **Keyword coverage.** Match the posting's required/preferred terms against the extracted text,
  in the posting's language. Prefer the posting's exact term over a synonym when it is truthfully
  applicable - ATS matching is often literal. Never add a keyword the profile does not support.

## Page Budget - Hard 2-Page Limit

The CV **must** fit on exactly 2 pages when compiled. Use these content limits as a guide:

| Section | Max budget |
|---------|-----------|
| Education | 3 entries (all degrees) |
| Experience | 3 entries (all roles), no bullets |
| Project | 4 entries, 3-5 sentences each |
| Patents | 3 entries, one line each |
| Certifications and Courses | 2 rows (Certifications, Courses), comma-separated |
| Skill set | 5 rows, comma-separated |

**If in doubt, cut rather than squeeze.** Reducing margins or line spacing to force-fit content
makes the CV look cramped and departs from the attached resume's structure.

## Relevance-weighted cutting (the right way to shrink a CV)

**Cut by signal, not by section.** Static priority lists ("remove oldest education first, then
shorten the earliest role...") are wrong when a relevant "lower-priority" item is competing with
an irrelevant "higher-priority" item. Since this template concentrates almost all narrative text
in the **Project** section, that is nearly always where cuts and expansions happen - Education
and Experience rows are already minimal and rarely worth touching.

For every candidate `Project` entry (or sentence within one), score three things:

1. **Relevance to THIS posting** - does the line hit a named tool, keyword, or stated
   responsibility in the job ad?
2. **Uniqueness** - is it the only place this claim appears, or is it duplicated elsewhere in the
   CV (e.g., also in Skill set)?
3. **Narrative load** - does the cover letter depend on it? If cutting the line would force you
   to rewrite a cover-letter paragraph, it is load-bearing.

Cut the lowest-total-score sentence or entry first.

### Practical order of cuts (easiest -> last resort)

1. **Redundant sentences within a `Project` entry** - if a `resumeItem` restates the same claim
   twice in different words, cut the weaker phrasing.
2. **Low-relevance `Project` entries.** If a posting has no ties to, say, "Dialogue Summarization
   using Generative AI" (e.g., a posting with zero NLP/summarization/RLHF overlap), that entry is
   the first full-entry cut - regardless of its position in the list.
3. **Low-relevance certifications/courses.** Drop items in the Certifications/Courses rows that
   don't touch the posting's stack before touching Project entries.
4. **Last-resort structural cuts.** Trimming a Patents entry, or (only if truly necessary)
   dropping the oldest Education entry. These should be rare - this template's Education and
   Experience sections are already minimal by design.

### Pitfalls to avoid

- Do not cut the one concrete `Project` entry the cover letter leans on. Relevance is measured
  against the cover letter you wrote, not just the job posting.
- Do not cut to fit if the fit is borderline. Prefer trimming a sentence within an entry over
  removing a whole entry for a near-miss overflow.

## Recommended Section Order

Fixed for this template - do not reorder sections per role, since the whole point of adopting
the candidate's original resume structure is consistency with it:

1. Header (name, LinkedIn, email, phone)
2. Education
3. Experience
4. Project
5. Patents
6. Certifications and Courses
7. Skill set
