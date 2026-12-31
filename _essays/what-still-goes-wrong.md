---
title: "What still goes wrong"
series: secagents
part: 3
written: "2026-12-24"
summary: "On one app I’d have done better picking leads at random."
---

The last post was the nice one, with real bugs in real projects. This one is about everything that doesn't work yet, and there is quite a lot of it.

## I failed my own exam three times

I tune the tool on published vulnerabilities. I take a real one, go back to just before the fix, and check how high the tool ranks it. On the nine I started with it looks great, all of them are in the first 80 leads, and that's how many a normal hunt goes through.

But I was looking at those nine while I was building it. It's like giving students the exam with the answers a week earlier and then being proud of the results.

Most of my first good findings were also in PHP apps, so I wanted to know if this is repeatable or if I just got lucky with PHP. (Also PHP started to bore me a little.) So I took apps the tool had never seen and scored each set once, before changing anything:

| | Known vulnerabilities | In the first 80 | What 80 random leads would have |
|---|---|---|---|
| Three Django apps | 19 | 3 | about 2 |
| Two PHP apps | 20 | 3 | about 1 |
| One very large Rails app | 121 | **0** | about 5 |

Yes, zero. On the Rails one I would have done better by picking leads at random.

The reason is pretty boring. That app declares most of its entry points in a way my tool couldn't read, so they were not on the map. More than half of the vulnerabilities had no lead at all, and the rest were very far down.

I spent the next two days teaching it, and now it has 10 of the 121 in the first 80. I can't really be proud of that number though, because by now I've seen the answers, and for a fair test I need a new app. So if somebody shows you a score for a tool like this, ask them if they saw the answers first.

I also ran full hunts on the three Django apps, twice each, and got no highs. Two of them gave me nothing at all. The third one gave me a few small things, and some of those turned out to be documented behaviour. My tool doesn't read documentation.

## It only knows what I taught it

I write the map code for each framework by hand. When an app does something I haven't covered, the tool doesn't tell me about it, it just sees less.

I found one of these holes by accident, when I was comparing my tool with a plain AI agent. At first I was winning by a lot. Then I gave the agent five times more budget and it caught up, and many of its extra bugs were in a part of the app my tool can't read at all. The agent just wandered in there, and mine never got a lead that would send it.

## A good idea that didn't work the first time

Several of my reports are right next to an older security fix. Somebody fixed the bug in one place and the same mistake was still there a bit further.

So I thought I had a method: take every published fix and search around it. I built it, tried it on five of my own cases and got five out of five.

Then I tried it on 32 cases it hadn't seen. I decided up front that at least 16 of them have to land in the first ten leads. It got 9. The normal ranking got 4, so maybe there is something there, but it's really not what those first five promised me.

So I tried it in a different way. Now the model gets one published fix, works out the rule behind it and looks for other places that need the same rule and don't have it. On one app I gave it 119 fixes. It came back with 100 findings and 84 of them survived the tool's own check. After reading those 84 against the code, 37 had some real effect. The rest were too small to matter, meant to work like that, switched off by default or just wrong, and two are still open questions.

On another app I gave it 50 fixes and there was nothing in it that I would report. So it works a lot better than the first version, but it depends on the app, and more than half of what it says still falls away when somebody reads the code.

## Severity goes wrong both ways

At least three bugs that I reported as high were rated medium by the tool. If I only read its highs I would have missed them.

It also happens the other way. In one hunt the only high was a bug in an installer, and it only works in a non-default setup. It's a real bug, but I wouldn't call it a high.

## Sometimes the framework already handles it

In one app the tool gave me six findings that looked completely right in the code, two of them highs. All six were false, and for the same reason. The framework blocks that kind of attack on its own and my tool didn't know about it.

At least I only have to teach it once and it works for every app on that framework.

## What it does on healthy code

I also ran it on three mature apps, just to see how much noise it makes when there isn't much to find. I got 15 findings, no criticals and one high.

I build a lab only when something looks like a high or a critical, so I built one for that app, and the high worked exactly like the tool described. But it needs permissions that the project already treats as trusted, so I expect they would tell me it's by design. The other two apps gave me only mediums and lows, so they didn't get a lab.

All together I checked about half of the 15, and none of those was made up. That's a good sign, but please don't read it as 15 bugs. A lot of it is small, or it's something the project does on purpose.

## One run is just one run

Models don't give the same answer twice. In one public benchmark the same setup scored 16%, 20% and 36% in three runs[^1]. Most of my comparisons are one run per side, so take them as a hint, I do the same.

I could have skipped this post, but a lot of what I improved in the last weeks came from this list, and it would be a bit unfair to show you only the wins.

Next: [Why every finding needs a human]({{ '/why-every-finding-needs-a-human/' | relative_url }})

[^1]: Harness, LLMScanBench Q3 2026: <https://www.harness.io/blog/llmscanbench-q3-2026-choosing-the-right-approach-for-ai-vulnerability-discovery>
