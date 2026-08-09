# Intelligent Resume Analyzer

A decision-support prototype for recruiters that scores and ranks candidate
resumes against one or more job descriptions — built as a single, dependency-free
HTML/JavaScript application.

**Live demo:** open `index.html` in any browser. No install, no server, no
internet connection required.

## Demo Video
🎥 [Watch the Intelligent Resume Analyzer Demo](https://drive.google.com/file/d/1YeWsNjzsCdG_uSDJZxUEiqH8W5av5zTZ/view?usp=sharing)

---

## Compliance with contest rules

| Rule | How this project satisfies it |
|---|---|
| No external packages, libraries, or third-party APIs for resume analysis | The entire JD-parsing, keyword-matching, and scoring engine (`index.html`, `<script>` section) is written in plain JavaScript using only language built-ins: `String`, `RegExp`, `Array`, `Object`, `Map`-style object literals, and `Math`. No `import`, no `require`, no `<script src="...">` to any third-party file. |
| All processing/comparison logic uses only built-in language features | Skill matching uses hand-written regex + word-boundary checks. Scoring uses arithmetic on the weighted formula. Sorting uses `Array.prototype.sort`. No ML libraries, no NLP frameworks, no model training/inference of any kind. |
| No external calls of any kind | The file makes **zero network requests** — no CDN scripts, no external fonts, no API calls. Confirmed by grepping the source for `http://`/`https://`: none found outside of comments. This also directly answers the original problem statement's cost/connectivity concern: the tool works fully offline once the file is opened. |
| Complete source code in the repo | Everything is in `index.html` (HTML + CSS + JS, no build step, nothing compiled or bundled). `sample-data/` contains the same sample JDs/resumes baked into the app, as plain text, for easy review. |

## What it does

**Mode 1 — Single-Role Screening**
One job title + one JD + many resumes → every resume is scored only against
that JD → ranked list with match %, status, matched/missing skills.

**Mode 2 — Multi-Role Classification**
Multiple job titles, each with its own JD + one mixed, uncategorized resume
pool → every resume is scored against *every* JD → each candidate is filed
under whichever role scored highest → grouped, ranked results, with a
"Not Suitable for Current Openings" bucket for anyone below the threshold.

Both modes are fully generic — you can add/remove any number of roles and
type any job title; nothing is hard-coded to the four sample roles.

## How the scoring works

```
Final Score = Skills × 0.50 + Education × 0.20 + Experience × 0.15 + Projects × 0.15
```

- **JD auto-parsing**: pasting a comma/line-separated JD (e.g.
  `Python, SQL, Machine Learning, B.E./B.Tech in CSE or IT, 0-2 years experience`)
  auto-classifies each token into a skill, an education requirement, or an
  experience requirement using regex + a small keyword vocabulary — no manual
  tagging needed.
- **Skill matching** is synonym-aware in both directions: a resume that says
  "ML" or "OOPs" still matches a JD asking for "Machine Learning" or "OOP",
  via a small hand-built synonym table (`SYNONYMS` in the script), not a
  trained model.
- **Education** matching checks degree level (B.E./B.Tech/MCA/etc.) and,
  where the JD isn't open to "related field", the field of study.
- **Experience** is extracted from phrases like "2 years experience" and
  compared against the JD's stated range, with partial credit for being
  close and a small allowance for being overqualified.
- **Projects** are considered relevant if a line mentioning "project" also
  contains one of the matched skills.
- **Dual-fit flagging** (Multi-Role mode only): if a candidate's top two
  role scores are within a configurable gap (default 8 points), they're
  flagged instead of being silently forced into one bucket.

Every score is fully explainable — click any candidate row to see exactly
which skills matched, which didn't, and why the score landed where it did.
The tool always recommends, never auto-selects or auto-rejects; the
recruiter makes the final call.

## Project structure

```
.
├── index.html                          # complete application (HTML + CSS + JS)
├── README.md
└── sample-data/
    ├── sample-job-descriptions.txt     # the 4 sample JDs used in the demo
    └── sample-resumes.txt              # 12 sample resumes, ### separated
```

## Running it

1. Clone the repo.
2. Open `index.html` directly in any modern browser (Chrome, Edge, Firefox).
3. Click **Load sample data** on either mode to see it working immediately,
   or paste your own JD(s) and resumes.

Resumes can be pasted as plain text (multiple resumes separated by a line
containing only `###`) or uploaded as `.txt` files via the file picker.
Per the contest constraints, this prototype intentionally does not parse
PDF/DOCX — that would require an external parsing library.

## Known limitations

This is a rule-based keyword/regex matcher, not a semantic model — it's
accurate on clearly-stated skills and reasonably resistant to common
abbreviations, but it can't infer skills that are implied rather than
stated. Short field abbreviations (e.g. "IT") can occasionally collide with
ordinary English words in free-text resumes. These are accepted trade-offs
for a fully offline, zero-dependency, rule-based prototype built under
contest constraints.
