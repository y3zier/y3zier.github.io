---
title: "Engineering new tools in an oversaturated market"
series: secagents
part: 0
written: "2026-12-24"
summary: "My report got accepted. Two other people had found the same bug."
---

Hi! In my day job I am an application security engineer. I was always really into CTFs and open source, but I never treated bug bounties or CVEs as my main goals. I modeled my security career around working closely with product teams, building sane automation and quality gates, and trying to detect issues as early as possible. Basically a standard shift-left engineer, trying more to prevent flaws than to find them at the end of the process, in code that is already written.

But…

I am also a hacker at heart. I love the dopamine rush when you pop the box, I love the feeling of finding a novel issue. And I love hard problems.

So I've been spending some of my evenings on an AI code scanner called `secagents`. And yes, I know, everybody is building one.

This is not a research paper. It's a blog of a guy who spent several evenings on a tool that finds real issues in heavily audited code, and who wants to write down what worked and what didn't.

One of my goals is to check if a new tool can still find something real in code that everybody has already scanned and tested to death. So I go for the hard targets on purpose.

## LLM open source scanning oversaturation

It feels like there is a new AI vulnerability harness every week. There are skill packs for coding agents, agents that try to crash the target and use the crash as proof, and static analysers with a model bolted on. Semgrep compared the open source ones[^1], Vercel built one together with a benchmark[^2], Cloudflare wrote a guide on how to build your own[^3], and the big AI labs of course run theirs too.

Most of them look at the same place, which is popular open source on GitHub. Makes sense tbh. It's public, it's free to clone, and the old advisories work as a free scoreboard.

You can see it in the numbers. On 18 December I counted the published advisories of three popular open source Django projects. In 2025 they had 25 between them, and in 2026 they had 149. Part of that is probably projects publishing more of what they fix, but I would bet that most of it is more people with more models reading the same code.

## In 2026

Models are good at reading code now, they are cheap, and everybody has the same ones. So if your harness is "give a strong model the repo and a good prompt", then the next person's harness does the same thing and you both find the same bugs at the same time. I already had one of those. My report got accepted, which is great, and I will share the credit with two other researchers who sent the same bug.

Maintainers are the ones who pay for it. curl ended its bug bounty in January after getting flooded with AI-written reports[^4], and it's not the only program that closed or paused this year.

The public numbers are also a lot less impressive than the marketing. On Vercel's benchmark the best run found 30.7% of the known flaws, and 20 out of 25 runs didn't get to 20%[^2]. In Harness's benchmark the same setup, run three times, scored 16%, 20% and 36%[^5]. And Semgrep found that plain coding agents fail on access control when the authorization is spread across files[^6], which is how most real web apps look.

So just finding something is not that special anymore. I think two things still are: looking at places where other harnesses don't look, and sending reports that somebody actually verified. The second one is very close to my day job, because the same flood is coming to product teams' pipelines, and nobody will read a tool that gives them a hundred plausible findings.

## What I did differently

Most harnesses give the model files. Mine gives it a map. Before any model runs, plain code goes through the app and works out all the entry points and what a caller has to pass to get to each of them. Then the model gets a ranked list of leads from that map, and a hunt costs me about a dollar.

I am not the only one who maps the app first. Semgrep's commercial product and the ABSENTIA paper[^7] do it as well, each in their own way. I teach my tool whole frameworks and never one specific app, and every change gets graded against real, already fixed vulnerabilities, without running any AI. More about it in [What I did differently]({{ '/what-i-did-differently/' | relative_url }}).

## Effects so far

I reported twenty bugs to eleven open source projects, all within about ten days in December. I ran my tool on every one of those projects first. Some of the bugs it wrote up on its own, some I worked out by hand from there, and I reproduced every single one live before sending it. Thirteen of the twenty look accepted or are already fixed. Ten of those fixes are out in a release, and one bug got fixed the same day I reported it. Another one was sitting in the code for over ten years.

I was stoked for days, to be honest. This is code that other researchers, and probably a lot of other people's LLMs, are looking at all the time.

The first three advisories came out on 26 December, all for Lychee, a photo gallery that you host yourself. Krayin and Pelican Panel followed around New Year, and the technical notes are in [Published findings]({{ '/published-findings/' | relative_url }}). Of those thirteen bugs, ten are now public. I'm keeping the other three projects unnamed for now. I keep the score in [Real findings]({{ '/real-findings/' | relative_url }}), including the ones that get downgraded.

A lot also doesn't work. On apps it had never seen, the tool did much worse than on the ones I tuned it on, and on one of them picking leads at random would have been better. That is in [What still goes wrong]({{ '/what-still-goes-wrong/' | relative_url }}).

## Human in the loop

None of this runs on autopilot and I don't think it should.

I run cheap hunts on DeepSeek, then go through what comes back with Claude Code and with my own eyes. I look for what the map got wrong, like an entry point it didn't see, a check it didn't understand, or an operation that has no reason to be on the list. Then I teach it the general rule for that framework and measure again. If a known vulnerability drops down the list and there is no good reason for it, the change goes back.

The bottleneck is me. The tool raises findings faster than I can verify them, and I do this in the evenings. But I also think that's the answer to the whole AI report flood. Using AI for research is fine, I do it every day. Just don't send things that nobody checked. I wrote more about it in [Why every finding needs a human]({{ '/why-every-finding-needs-a-human/' | relative_url }}).

I started this as the hacker half of me, and it turned out that the boring shift-left half had most of the good ideas, like measuring everything and keeping a quality gate. I am still surprised how well it works.

Next: [What I did differently]({{ '/what-i-did-differently/' | relative_url }})

[^1]: Semgrep, comparing open-source AI code security harnesses (2026): <https://semgrep.dev/blog/2026/comparing-open-source-ai-code-security-harnesses>

[^2]: Vercel, DeepsecBench: <https://vercel.com/blog/deepsecbench-evaluating-model-performance-in-finding-cybersecurity-vulnerabilities>

[^3]: Cloudflare, build your own vulnerability harness: <https://blog.cloudflare.com/build-your-own-vulnerability-harness>

[^4]: Daniel Stenberg, the end of the curl bug bounty (January 2026): <https://daniel.haxx.se/blog/2026/01/26/the-end-of-the-curl-bug-bounty/>

[^5]: Harness, LLMScanBench Q3 2026: <https://www.harness.io/blog/llmscanbench-q3-2026-choosing-the-right-approach-for-ai-vulnerability-discovery>

[^6]: Semgrep, finding vulnerabilities in modern web apps using Claude Code and OpenAI Codex (2025): <https://semgrep.dev/blog/2025/finding-vulnerabilities-in-modern-web-apps-using-claude-code-and-openai-codex>

[^7]: ABSENTIA, arXiv:2610.00977: <https://arxiv.org/abs/2610.00977>
