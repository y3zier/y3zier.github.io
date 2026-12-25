---
title: "Real findings"
series: secagents
part: 2
written: "2026-12-24"
summary: "Twelve reports to eight projects, including the ones that got downgraded."
---

*I update this page when something changes. Last update: 24 December 2026.*

Everybody who builds a tool like mine says that it finds real bugs, so I'd rather just show the list. Here is everything I reported, what the maintainers said, and what happened later, also when a report gets downgraded or rejected.

All twelve started from a place my tool pointed me to. Some of them it wrote up on its own, and some I worked out by hand from there. I reproduced every one of them live before sending it.

There are no project names until the advisory is public. When it is, the row gets a name and a link, and I will write a separate post about the bug.

## The score so far

| | |
|---|---|
| Reports sent | 12, to 8 open-source projects |
| Look accepted | 5 |
| Fixed in a release | 1 |
| Waiting for an answer | 7 |
| Advisories published | 0 |

## The reports

| # | Project | Sent | Severity: filed → now | In the code for | Written up by | Where it stands |
|---|---|---|---|---|---|---|
| 1 | A | 16 Dec | High → High | under 2 years | tool | Accepted, fixed the same day, released |
| 2 | B | 16 Dec | High → High | 5 years | tool | Accepted; two others had reported it too |
| 3 | B | 16 Dec | High | almost 5 years | tool | Waiting |
| 4 | C | mid-Dec | High | over 10 years | tool | No answer yet |
| 5 | C | mid-Dec | High | not dated | me | No answer yet |
| 6 | D | 18 Dec | High | not dated | tool | No answer yet |
| 7 | E | 22 Dec | High → High | not dated | tool | Looks accepted |
| 8 | F | 22 Dec | High | not dated | tool | Waiting |
| 9 | G | 22 Dec | High | not dated | me | Waiting |
| 10 | G | 22 Dec | High → Medium | not dated | me | Accepted, lowered |
| 11 | G | 22 Dec | High → Medium | not dated | me | Accepted, lowered |
| 12 | H | 22 Dec | High | not dated | tool | Being worked on |

"Written up by: me" means that the tool pointed at the place and I did the rest.

I only report highs on open source. I test everything by hand, my time is always the biggest bottleneck, and I'd rather spend it on something that matters for the people running that software. That's why you won't find mediums here, unless a maintainer decided that my high is a medium.

## What I see in it so far

Old bugs can survive a lot. I dated four of the twelve from git history. One of them was over ten years old and two were around five. What surprised me is that in all three somebody had edited the same function or file in the six months before my hunt, and in two cases that edit was a security fix.

I am also not alone there. Number 2 was reported by two other people as well.

I filed all twelve as high, and two of the five that look accepted came back as medium. It happens the other way too, because the tool itself had rated at least three of my highs as medium.

And it's still very early. The oldest report is a bit over a week old and most of the table is waiting. Some of it may end badly, and I'll update it then as well.

Next: [What still goes wrong]({{ '/what-still-goes-wrong/' | relative_url }})

## Changes

- 24 December 2026: first version.
