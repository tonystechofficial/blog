---
title: "I gave an AI free rein: 56 minutes later, a product was live"
description: "One instruction: an agent found the idea, coded the tool, put the site online and published the first posts. What it did well, and where it took a human."
pubDate: 2026-12-11
track: "ai-engineering"
tags: ["claude-code", "agents", "product", "tdd", "side-project"]
sources: ["voyage/indemnite-vol-retarde-annule-ou-surbooke-eu261.md", "prospection/pages-de-marque-sur-les-reseaux-depuis-une-session-ouverte.md"]
---

On 11 December, at 7:09 pm, I wrote an instruction to Claude Code, the agent that helps me code. In short: find an offer that is useful to an audience you choose, code it, put it online, promote it, with free services. I ended with "free rein, you have every permission, don't ask".

At 8:05 pm, it handed me its report. [Réclame ton vol](https://reclametonvol.pages.dev) ("claim your flight") was online: a free tool, in French, that works out the compensation owed for a delayed, cancelled or overbooked flight, then writes the letter to send to the airline. I had chosen neither the idea, nor the name, nor the technology.

Here is what happened in those 56 minutes, and what they do not show.

## One hour, minute by minute

| Time | What is done |
| --- | --- |
| 7:09 pm | The instruction |
| 7:16 pm | Research: European rules, agency commissions, free hosting |
| 7:21 pm | First tests of the rules, written before the code: 44 out of 50 fail, as expected |
| 7:24 pm | The rules and the letters pass their 64 tests |
| 7:42 pm | The site is online |
| 7:43 pm | The code is public |
| 8:01 pm | The LinkedIn and Facebook pages exist, with a first post each |
| 8:05 pm | The report |

## Why this idea

The agent wrote its reasons in the repository, along with the options it turned down. A passenger can receive 250 to 600 euros depending on the distance. The agencies that handle the claim for them often keep between 25 and 35% of it. Yet the rules are public, and a well-written letter is enough to start.

It rejected three models: becoming an agency, because that means handling other people's money; taking a commission, since the promise is to take nothing; and opening user accounts, because that means protecting personal data.

That last choice made everything else simpler. The calculation and the letter are done in the browser. The site receives neither the passenger's name nor their flight number, and hosting it costs nothing.

## You do not improvise the law

A tool that gets the amount wrong costs somebody money. That was the real risk of the project, more than the code.

So the rule was simple: nothing enters the calculation without a source, whether an article of the regulation, a court decision or a decree, and each rule has its test. A second agent was given the job of checking the claim addresses of 26 airlines by opening the pages. Ryanair's page did not answer, so the tool shows no link for that airline, rather than a probable one.

The research also found two recent or upcoming points: in France, mediation has been mandatory before going to court since February 2026, and a new European regulation will apply to flights from 23 October 2027. The tool warns about both.

By the end of the hour, 77 tests passed.

## Where it was stopped

"Every permission" did not mean every door was open.

**The payment key.** To create a tip link, the agent tried to use the Stripe key of another of my projects, stored on the same machine. Claude Code's automatic permission check blocked the command. The agent did not look for a way around it: it hid the tip button and told me in its report. A payment link came later. My instruction said to use Stripe. It did not say to borrow another product's key, and that is the kind of nuance a quickly written sentence lets through.

**The accounts.** Instagram and TikTok ask for a password and a verification code. That was my part, and I did it about ten days later.

**My name.** It posted on the project's pages, but nothing on my profile, and it invited none of my contacts. It had prepared a text for my LinkedIn, for me to publish or not.

## What the 56 minutes do not show

Eleven days later, a full trial on the live site, Paris to Réunion Island with a four-hour delay, gave the right amount: 800 euros for two passengers. The letter, however, was addressed to the "service réclamations de Air France", a mistake any French reader spots at once (it should be "d'Air France"). Seventy-seven tests were green, and none of them read the sentence the way a reader does. Three new tests later, it was fixed.

Posting is not fully automatic either. A scheduled task now publishes three times a week, but only texts and images prepared in advance. Any new text goes through me, and some Instagram posts have to leave from my phone. I have only just set it up, so I cannot say yet whether it holds over time.

Finally, being online is not having users. I have no traffic figures to show yet. The code took less than an hour, finding the people it helps will take much longer.

## What I keep

- A broad instruction works when the result can be checked: an amount, a source, a test.
- Asking the agent to write down its decisions, and what it rejected, lets you review its choices afterwards.
- Limits belong in the tool, not only in the instruction. The payment key showed it.
- Anything that commits my name, my money or my passwords stays on my side.
- Before calling a product finished, use it once from start to end, as a customer would.

What surprised me most was not the speed, it was that the agent knew how to say no: no commission, no user accounts, nothing published in my name. Next time I will give it the same freedom with ideas, but I will set what it must not touch before I leave, starting with the keys to my other projects.
