---
name: vertical-pipeline
description: How AI Use Cases content moves from brief to live — which role does what, which gates are mandatory, and how merged content is promoted to the site. Load before planning, writing, reviewing or publishing content.
---

# Content pipeline

The content side of the `sdlc` skill's steps 3 to 7. This repo's agents state
only what is specific to AI Use Cases; the shared contract is here.
Content lives in `content/usecases/`. Use paths relative to this repo.

## Shape A: strict roles (blog, use cases, labs)

| Order | Role | Does | Passes when |
|---|---|---|---|
| 1 | Lead | Reads the issue, checks existing coverage, writes the brief | The brief names what is new |
| 2 | Writer | Researches and drafts. No file writes | One complete draft returned |
| 3 | QA Engineer | Checks the diagram, if there is one | `PASS` |
| 4 | Reviewer | Judges quality without seeing the writer's reasoning | `PASS` |
| 5 | AppSec Engineer | Checks content and planned paths | `PASS ✓` |
| 6 | Publisher | Writes the files and updates the index | Content checks are clean |
| 7 | AppSec Engineer | Audits the files as written | `POST-BUILD PASS ✓` |
| 8 | Lead | Reports the result, and what is left before it is live | — |

## Shape B: parallel specialists (SkillUp)

Used when one request needs several content types with different shapes. The
lead researches and classifies; AppSec Engineer passes the plan; each
specialist writes only to its own folder; AppSec Engineer audits the result.

## Going live

Merging here does not publish. `ajch_platform` serves this content at one
pinned commit, so a second pull request there has to move the pin:

```bash
gh workflow run promote-content.yml -R ajeetchouksey/ajch_platform \
  -f vertical=<blog|skillup|usecases|hol-labs> \
  -f repo=<owner/repo> -f sha=<merge commit SHA>
```

That opens a promotion pull request, which needs its own approval. Report
content as live only after it merges and the page has been opened.

## Rules

1. Only the Publisher (Shape A) or a specialist (Shape B) writes files. Lead,
   Writer and gate roles never do.
2. No gate is skipped, for any size of change. A failed gate goes back to the
   author with the findings unchanged.
3. Publishers and specialists write only under `content/usecases/`.
