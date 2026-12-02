---
status: emergent
scope: company
description: "Learnings and rejected patches for scout"
last-reviewed: 2026-11-22
tags: [skills, memory, learning]
related: []
---

# scout, memory

Third leg of the skill folder. Read at stop 0 of every run, written only on one of the three triggers: an operator correction, a STOP record, or a lesson the skill did not carry before. A run that produces none of them writes nothing.

## Tool ledger

Which tool answered which kind of page, and what failed to render. Read at stop 0 and written at stop 5, so a run does not rediscover it.

| Date | Variant | Page kind | Tool that answered | Failed renders |
|---|---|---|---|---|
| 2026-11-26 | company | site pages with counters, tabs and the corporate case studies, the subdomains | Firecrawl scrape, 15 calls | knowledge.talentgarden.com root and one master page linked from the AI page, both 404 |
| 2026-11-26 | company | LinkedIn school page, founders, press, the business register, the blog's pricing guides | Exa search, 8 calls | the LinkedIn page read from the search index, not opened; Playwright locked by a parallel session |
| 2026-11-26 | competitors | the field, 31 candidates in three clusters | Exa search, 8 calls, no scrape | none |
| 2026-11-26 | competitors | the three confirmed, their corporate pages, PDF reports and case studies, the alternatives' surveys and the funding call | Firecrawl scrape 8 calls, Exa search 9 | none; LinkedIn headcounts not read |
| 2026-11-26 | audience | the Italian corporate pages and subpages, the public administration page, procurement records and PDFs | Firecrawl scrape 10 calls, 2 searches | one 404; the Italian pages held an offer the English ones lacked |
| 2026-11-26 | audience | leaders' interviews, job ads on BambooHR and Built In, employee profiles | Exa search 6, fetch 1 | none; no FAQ page found |
| 2026-11-26 | narrative | the Italian corporate subpages, the paper landing, the blog | Firecrawl scrape 7, Exa search 7, fetch 2 | none |
| 2026-11-26 | narrative | the Meta and LinkedIn ad libraries | the Chrome browser, 3 navigations | Firecrawl returned an empty body on Meta and failed twice on LinkedIn; Playwright locked |
| 2026-11-26 | voice | stylesheets, font loader, logo SVG, the blog's RSS and tag pages | curl, and Firecrawl branding twice as the cross-check | Firecrawl gave #EF5350 as link colour, a date picker's red; the stylesheet won |
| 2026-11-26 | voice | the company's and the leaders' LinkedIn posts, the Substack feed | Exa search 5 | none; no public press kit, a private Brandfolder |

## Learnings

_(empty)_

## Rejected patches

_(empty)_

## STOP records

_(empty)_
