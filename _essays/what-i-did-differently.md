---
title: "What I did differently"
series: secagents
part: 1
written: "2026-12-24"
summary: "Why the biggest part of my AI scanner has no AI in it."
---

At the beginning of December I was not happy with my scanner at all. It was a bunch of AI agents reading code, and they kept duplicating each other's work. I wanted something deterministic underneath, some kind of graph of the app that knows the entry points, the sources and the sinks, and what is actually reachable from where.

That graph is now the biggest part of the tool and there is no AI in it. I call it the map. The model only starts working once the map is ready.

## The map

Say an app has a page that shows an invoice. I want to know three things about it:

1. Can anybody open it, or do you have to be logged in?
2. If you are logged in, do you need some role?
3. If you have the role, does it have to be *your* invoice?

In a lot of real code the first one is handled, the third one is forgotten, and it all looks fine in review, because you can see that there is a check.

The answers are also almost never in one place. One is in the routes file, another in some parent class, another in a config. A model that goes file by file can see all of these pieces and still never put them together.

So my tool does that part up front. For every entry point it works out what the caller had to pass before the code answers. That can be nothing, a login, a role, or access to that one record. It also lists the dangerous operations, like SQL, shell commands or file access, and which entry points lead to them. It all runs on my laptop, and since there is no model involved it costs nothing.

## I teach it frameworks, never apps

I knew that Semgrep was doing something in this direction. There is also a research paper from October 2026 called ABSENTIA [1], which I hadn't read when I built mine. They also build a map first, but they do it differently.

In ABSENTIA a model reads each app and writes the patterns for its map. The authors say that every app decides on its own who can do what, so "no rule written in advance carries to the next."

I am betting on the opposite. Thousands of apps are built on the same few frameworks, and they check who is calling in the same few ways. So I teach the tool a framework once, in normal code, and I never put names from one specific app in there. The same code always gives the same map, and I can write tests for it like for anything else.

It has a price, because somebody has to write that code. ABSENTIA can start on a framework it has never seen and mine can't.

## Leads and budget

From the map I get hundreds of leads, sometimes thousands. The tool ranks them and the model goes from the top until the budget ends. One hunt on a real app costs around a dollar.

The downside is pretty obvious. If a real bug sits too low on the list, nobody ever looks at it. That's why I spend so much time on the ranking.

## Grading it without any AI

I take a real vulnerability that was already published and fixed, go back to the commit just before the fix, build the map, and check how far down the list that bug is. No model runs, so it's free, and I get the same answer every time. In AppSec terms it's a regression test for a scanner.

I started with nine of them:

| Published vulnerability | Place before | Place after |
|---|---|---|
| Invoice Ninja, unsafe deserialization | 553 | 8 |
| Pterodactyl, file inclusion without a login | 211 | 2 |
| Akaunting, command injection | 161 | 4 |
| NocoDB, path traversal | 33 | 7 |
| Langflow, code execution without a login | 24 | 2 |
| changedetection.io, template injection | 13 | 4 |
| NocoDB, SQL injection | 10 | 20 |
| BookStack, SSRF | 9 | 11 |
| Cachet, SQL injection | not on the list | 5 |

Seven went up and two went down. Before anybody gets too excited (me included), I improved the tool by looking at exactly these nine, so this only shows that it can learn. How it does on apps it has never seen is a different number and a much worse one. I wrote about that in [What still goes wrong]({{ '/what-still-goes-wrong/' | relative_url }}).

Now every change goes through this, on twenty test cases. If a known bug drops down the list, I want to know why before the change stays in.

## Does the map help?

I checked it on one big, mature app that is not in the set I tune on. It was the same model every time:

| | Real problems | Tokens |
|---|---|---|
| My tool without the map | 1 | 0.42M |
| Plain AI agent, reads whatever it wants | 2 | 0.98M |
| My tool with the map | 7 | 0.98M |

Looks great, right? Then I gave the plain agent five times more tokens and it caught up, with around nine problems, and most of them were different from mine.

So I would say the map gets you there a lot faster, at least in the parts of the app it can read. It was also only one run each on one app, so don't treat it as a benchmark.

Everybody has the same models now, so I think it makes more sense to work on everything around the model. That's the part I can test, and I can see if it's getting better or worse.

Next: [Real findings]({{ '/real-findings/' | relative_url }})

---

[1] ABSENTIA, arXiv:2610.00977: <https://arxiv.org/abs/2610.00977>
