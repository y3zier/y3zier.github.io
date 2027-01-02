---
title: "Real findings"
series: secagents
part: 2
written: "2026-12-24"
summary: "Twenty bugs in fifteen reports to eleven open source projects."
---

*I update this page when something changes. Last update: 2 January 2027.*

Everybody who builds a tool like mine says that it finds real bugs, so I'd rather just show the list. Here are the open source reports I'm keeping track of, what the maintainers said, and what happened later, also when a report gets downgraded or rejected.

I ran my tool on every one of these projects first. Some of the bugs it wrote up on its own, and some I worked out by hand from there. I reproduced every one of them live before sending it.

There are no project names until the advisory is public. When it is, the row gets a name and a link, and I write a post with the technical details.

## The score so far

| | |
|---|---|
| Reports on this list | 15, to 11 open-source projects |
| Bugs in them | 20 |
| Accepted or fixed | 13, including 1 that looks accepted |
| Fixed in a release | 10 |
| Of those 13, still private | 3 |
| Waiting for an answer | 7 |
| Public bugs | 10 |

Number 15 is one report with six bugs in it, and all six are fixed. That's how I got twenty bugs out of fifteen reports.

Number 14 is the one that looks accepted. Number 12 is being worked on, but I'm still counting it as waiting.

## The reports

| # | Project | Sent | Severity: filed → now | In the code for | Written up by | Where it stands |
|---|---|---|---|---|---|---|
| 1 | A | 16 Dec | High → High | under 2 years | tool | Accepted, fixed the same day, released |
| 2 | B | 16 Dec | High → High | 5 years | tool | Accepted; two others had reported it too |
| 3 | B | 16 Dec | High | almost 5 years | tool | Waiting |
| 4 | C | mid-Dec | High | over 10 years | tool | No answer yet |
| 5 | C | mid-Dec | High | not dated | me | No answer yet |
| 6 | D | 18 Dec | High | not dated | tool | No answer yet |
| 7 | Pelican Panel | 22 Dec | High → High | not dated | tool | [Published](https://github.com/pelican/panel/security/advisories/GHSA-2jvv-97mr-x7fh), fixed in 1.0.1 |
| 8 | F | 22 Dec | High | not dated | tool | Waiting |
| 9 | Lychee | 22 Dec | High → Medium | not dated | me | [Published](https://github.com/LycheeOrg/Lychee/security/advisories/GHSA-mr6w-52xv-mjr9), fixed in 8.0.0 |
| 10 | Lychee | 22 Dec | High → Medium | not dated | me | [Published](https://github.com/LycheeOrg/Lychee/security/advisories/GHSA-jq4c-594q-qq36), fixed in 8.0.0 |
| 11 | Lychee | 22 Dec | High → Medium | not dated | me | [Published](https://github.com/LycheeOrg/Lychee/security/advisories/GHSA-x8cg-r9cp-94fr), the new interface in 8.0.0 doesn't have it |
| 12 | H | 22 Dec | High | not dated | tool | Being worked on |
| 13 | I | 18 Dec | High | not dated | me | Waiting |
| 14 | J | 22 Dec | High | not dated | me | Looks accepted |
| 15 | Krayin | mid-Dec | 4 High, 2 Medium → see the CVEs | not dated | tool and me | [All six public]({{ '/published-findings/' | relative_url }}), all six fixed in 2.2.9 |

"Written up by: me" means that the tool pointed at the place and I did the rest.

I usually only report highs on open source. I test everything by hand, my time is always the biggest bottleneck, and I'd rather spend it on something that matters for the people running that software. That's why you won't find many mediums here. Two of them went along with four highs in number 15, and the other three are there because a maintainer decided that my high is a medium.

## The public ones

Six of the ten are in Krayin, three in Lychee and one in Pelican Panel. I'm credited on four of the Krayin CVEs. The technical notes on Krayin and Pelican Panel are in [Published findings]({{ '/published-findings/' | relative_url }}), and Lychee has its own post.

### Lychee

Lychee is a photo gallery that you host yourself. I sent three reports on 22 December, version 8.0.0 came out two days later, and on 26 December all three advisories were public. I filed them as high and they were published as medium.

- **Album password (number 9).** You can put a password on a public album. The album's setting for full size photos still counted for people who never typed that password, so if the same photo was also in an album they could open, they could get the original. I also reported the downloads, but that part is how it's meant to work.
- **Album cover (number 10).** Somebody who was allowed to edit your private photo could set it as the cover of their own public album, even if the photo wasn't in that album, and then every guest could see it.
- **Map (number 11).** A GPX track could be a valid track and valid JavaScript at the same time. Together with a photo title that the old map showed as HTML, it was enough to run a script in the browser of whoever clicked that photo on the map.

All three were sitting next to something that had already been reported and published before. Numbers 9 and 11 get around an earlier fix, and number 10 is in the same code as an older advisory. The whole story is in [Three Lychee bugs right next to older fixes]({{ '/three-lychee-bugs/' | relative_url }}).

## What I see in it so far

Old bugs can survive a lot. I dated four of them from git history. One of them was over ten years old and two were around five. What surprised me is that in all three somebody had edited the same function or file in the six months before my hunt, and in two cases that edit was a security fix.

I am also not alone there. Number 2 was reported by two other people as well.

I filed reports 1 to 12 as high. Of those twelve, six look accepted or are fixed, and three of those six came back as medium. It happens the other way too, because the tool itself had rated at least three of my highs as medium.

And it's still very early. The oldest report is almost three weeks old and 7 of the 20 bugs are waiting for an answer. Some of it may end badly, and I'll update it then as well.

I also sent three reports to a paid bug bounty program, and those are not in the table. Two were closed as duplicates, and one passed the first check and is waiting for the real one. I can't say more about them for now.

Next: [What still goes wrong]({{ '/what-still-goes-wrong/' | relative_url }})

## Changes

- 2 January 2027: Krayin (15) and Pelican Panel (7) are public, so they have names now. The technical notes on both are in [Published findings]({{ '/published-findings/' | relative_url }}).
- 31 December 2026: added numbers 13 to 15. They were sent earlier in December and were missing from this list. All six bugs from number 15 are fixed in a release.
- 26 December 2026: the first three advisories are public, all for Lychee. Number 9 was accepted and lowered to medium.
- 24 December 2026: first version.
