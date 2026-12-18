---
type: index
created: 2026-09-16
tags: [index, published]
---
# Publication Log

*What has gone out, where, what it came from, and what came back.*

[[Publishing is not Marketing]] — a durable catalogue of public thinking. Recognition, not persuasion. Years, not quarters.

| Date | Piece | Where | From | Status | Came back |
|---|---|---|---|---|---|
| 2026-09-17 | [[Questions I am sitting with]] | [reyor.co.uk](https://www.reyor.co.uk/desk/questions-i-am-sitting-with/), then LinkedIn | the whole `20`/`25` layer | **published** — row corrected 2026-11-09: it still read *rewritten by Tom, near ready* while the piece had been live since 2026-09-17. The vault's own frontmatter said `published`; only this log was behind | — |

| 2026-09-21 | [[When change has impact, what duty do we owe others?]] | [reyor.co.uk](https://www.reyor.co.uk/desk/when-change-has-impact-what-duty-do-we-owe-others/) | [[OQ-13 Enumerate the Duties]] | **live** — set live by the website session | — |

| 2026-09-30 | [[What is justice?]] | [reyor.co.uk](https://www.reyor.co.uk/desk/what-is-justice/) | [[OQ-10 Condemnation as Kindness's Shadow]] | **published** | — |

| 2026-10-02 | [[On being lost]] | [reyor.co.uk](https://www.reyor.co.uk/desk/on-being-lost/) | [[Tension without Immotion]] | **published** | — |

| 2026-10-30 | [[Do I need to raise to hire more engineers?]] | [reyor.co.uk](https://www.reyor.co.uk/desk/do-i-need-to-raise-to-hire-more-engineers/), The Desk | `/desk` brief, reyor-website #420 | **published**, revised same day — first *practice* piece; drafted by Claude, rewritten by Tom. Second CTA cut and the offer moved to the close. | — |

| 2026-11-06 | [[How do I scale engineering without funding?]] | [reyor.co.uk](https://www.reyor.co.uk/desk/how-do-i-scale-engineering-without-funding/), The Desk | `/desk` brief, reyor-website #420 | **published** — second *practice* piece. Quote used with explicit written permission. | — |

| 2026-11-12 | [[Do I need a CTO or a CPO?]] | [reyor.co.uk](https://www.reyor.co.uk/desk/do-i-need-a-cto-or-a-cpo/), The Desk | a brief, drafted by Claude | **live** — third *practice* piece, and the first to sell the fractional CPTO seat directly, so it declares that interest in the opening. Receipts and all three external citations verified before publication. The £20m affordability line gained *in my experience* before it went out. Confirmed live 2026-11-12, and the cluster now links both ways | — |

| 2026-11-20 | [[Why are my developers slow to ship?]] | [reyor.co.uk](https://www.reyor.co.uk/desk/why-are-my-developers-slow-to-ship/), The Desk | a brief, drafted by Claude | **published** — fourth *practice* piece, renamed from *Why is my engineering team slow?* in the rewrite. Cites all three earlier practice pieces, so the Desk cluster now has a visible hub. First piece under the ask limit rather than the link cap. Two typos fixed, and the cost line restored to the receipt's fuller version with Tom's agreement. `question:` was a leftover from the rename and now matches the title. Confirmed live 2026-11-20; the three earlier practice pieces link back to it (vault `8ce5ef4`, site PR #648) | — |
| 2026-12-03 | [[Why do our deadlines keep slipping?]] | [reyor.co.uk](https://www.reyor.co.uk/desk/why-do-our-deadlines-keep-slipping/), The Desk | a `/desk` brief; **written by Tom** | **published** — fifth *practice* piece and the first written by Tom rather than drafted by Claude: three hours, cold, from the brief. Tells the `teams-that-forgot-why` story with the forecasting method that produced it, under Tom's ruling that a piece may expand a case study as long as the figures stay fixed. One citation was attached to the wrong paper and has been moved. Step 2 gained a caution against building the curve upside down; the exact formula stays out by Tom's choice. Confirmed live 2026-12-03; the slow, scale and CPTO pieces link back to it. The raise piece doesn't: nothing in it is about dates | — |
| 2026-12-18 | [[How do I grow without investors?]] | [reyor.co.uk](https://www.reyor.co.uk/desk/how-do-i-grow-without-investors/), The Desk | a `/desk` brief; **written by Tom** | **published**: sixth *practice* piece and the second written by Tom. The first to answer for the whole business rather than for engineering, and the first with a diagram inside it. Receipt and external figures checked before publication; what couldn't be confirmed is in its notes. Confirmed live 2026-12-18; the raise, scale, slow and deadlines pieces link back to it. The CPTO piece doesn't: it is about which seat to fill, not how to pay for growth | — |

## Statuses
`draft` → `ready` → `published` → responses logged in [[Encounters Index|75 Encounters]]

**Where things live:**
- `15 Published/Drafts/` — a piece while it is being written. Never public.
- `15 Published/` — a piece once it is published: moved up out of `Drafts`, with `status: published`. Promotes to the public repo.
- `15 Published/Notes/` — each piece's `Notes — <title>` formatting handover: anything the person or agent converting it needs to know — callouts that must become styled asides, deliberate typography, links that must survive. Editorial commentary never lives in the publishable file. Never public.

→ [[Publishing — the Website Side]] for how a piece becomes a page on reyor.co.uk.

## The rule that makes this a loop, not an archive
A piece is not finished when it is published. It is finished when whatever came back has been logged as an encounter, and any question it raised exists as an `OQ` or a `UQ`. Otherwise the public layer is a broadcast rather than a test, and the point of publishing was to be tested.

## The two repositories

**Private — the system of record.** `/Users/tomhill/Documents/Git/Symmetric Sovereignty`, everything, one commit per session.

**Public — https://github.com/tom-hill/symmetric-sovereignty** — 115 notes, receiving only promoted content. Created 2026-09-16.

Promote with `./.tools/publish.sh`, then review the diff and push. The script only ever writes private → public, and publishes only the whitelist. Excluded and why:

| Excluded | Why |
|---|---|
| `50 Notebook`, `90 Assets` | The handwritten notebook. Where the thinking is done and where being wrong in private is the point |
| `70 Threads` | Dialogue transcripts — personal and commercial throughout |
| `60 Practice` | Reyor commercial material |
| `75 Encounters` | Other people's words, before consent → [[UQ-02 What Is Owed to the People Who Sharpen This]] |
| `00 Index/Provenance` | References the private journal |
| `15 Published/Drafts` | A draft becomes public when it is published, not while it is a draft |
| `15 Published/Notes` | Formatting handovers — commentary about a piece, not the piece |
| any `type: publication-notes`, or `type: publication` with `status: draft` | The same two rules by frontmatter, so a misfiled file is still held back |
| `80 Ways of Working/Tools.md` | Live commercial channels |
| `Claude/Findings` | Weekly operational analysis; churns, and cites private notes |

`20 Open Questions` and `25 Unasked Questions` promote **by default** — the questions are what Tom committed to publishing openly, and they carry the least friction of anything here.

**The rule that must not break:** the public repo only ever *receives*. Never make the private repo public — its history carries everything that was ever in it.

> [!claude]
> The friction is the risk. [[Thread — Outreach Avoidance]] already diagnosed avoidance of publishing, and "not promoted yet" is a comfortable new costume for it. If two sessions pass with nothing in the `published` state, that is the avoidance, not a scheduling problem.

## Links
[[Publishing is not Marketing]] · [[Outreach and Content]] · [[Theory of Change]] · [[UQ-01 Publishing Reversibly]]
