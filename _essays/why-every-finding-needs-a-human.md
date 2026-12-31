---
title: "Why every finding needs a human"
series: secagents
part: 4
written: "2026-12-24"
summary: "My AI found five mistakes in its own write-up. All in my favour."
---

My tool raises findings faster than I can check them. In open source projects alone it has marked more than a hundred places as high or critical, and I have fifteen reports on the list. Some of those places are just wrong, but I only know which ones after I check them, so the difference between those two numbers is basically my evenings.

## It looks right and then it doesn't work

Models are really good at reading code. They will take you from the request to the dangerous line and every step on the way will be true. Then you run it and nothing happens, because something three layers away stops it.

I had several findings like that. They looked solid in the code and then fell over in the lab. So I treat everything the tool gives me as a maybe, and before I send anything I:

1. go through the whole path in the code, with an AI assistant and with my own eyes
2. build a lab and reproduce it live
3. check if somebody already reported it
4. think about how bad it really is, who gets hurt and what the attacker needs to have first
5. write a report that a tired maintainer can follow

Building labs takes time, so I only do it when something looks like a high or a critical. The rest has to wait.

## The tool points and I dig

The twelve reports I originally listed all started from a place the tool pointed me to. Eight of them it wrote up on its own. With the other four it sent me to the right place, but the bug I ended up reporting was not in its findings and I worked it out by hand.

The tool is great at going through hundreds of leads and saying "look here". Deciding which of them is worth an evening is still on me.

## How bad is it?

You can't read severity from the code alone. It depends on who gets hurt, what they can lose, and what the attacker already has.

The tool had rated at least three of my highs as medium. And maintainers have already lowered three of my highs to medium, so I am not always right about it either. They know better than me how people use their software.

## AI also oversold me my own results

I use AI to go through results and to help me write these posts too, and it needs the same checking.

At one point it wrote up a test for me as a clear win for my tool. I said it looks good. Later I asked if I am getting my results wrong. It went back to the logs and found five false claims in its own text, all of them in my favour. For example it said that the other side worked for 133 minutes, when really it was 57 and the rest was a pause between two runs.

It didn't make any of that up from nothing. The 133 was a real number, it just didn't mean what the text said. My false findings look exactly the same, with every step true and the conclusion wrong.

It also went the other way. It gave my tool credit for only eight reports out of twelve, because that's what it could see in the files. How I got to the other four was only in my head.

## Why not just send everything?

Because there is a person on the other side who has to read it. curl ended its bug bounty after a flood of AI-written reports[^1]. A lot of open source is somebody's evening project, same as mine, and a report that sounds right and isn't can eat that whole evening.

I do this because I like it, and because helping open source projects secure themselves for free is a pretty good use of a scanner. Flooding them with maybes would be the opposite of that.

## What's next

I want to be a smaller bottleneck. The next thing I'd like to build is a sandbox where the tool tries to prove its own findings before it shows them to me. That could take a lot of the lab work off me. Deciding how bad something is and what is worth somebody's time will stay with me, I think.

After this one I will write about the bugs themselves, when the advisories are public. The first post is already there: [Three Lychee bugs right next to older fixes]({{ '/three-lychee-bugs/' | relative_url }}).

Back to the list: [Real findings]({{ '/real-findings/' | relative_url }})

[^1]: Daniel Stenberg, the end of the curl bug bounty (January 2026): <https://daniel.haxx.se/blog/2026/01/26/the-end-of-the-curl-bug-bounty/>
