---
layout: post
title: "i wanted to own my ai compute, so i started a company"
date: 2026-12-23 13:55:00 -0800
comments: true
categories:
---

a little over a year ago, i quit my job in tech without a clear plan for what i’d do next. i knew i wanted to take a break, spend time with my family and then decide.

i’d be lying if i said it was easy. after almost 20 years of working pretty much nonstop, it turns out i’m not particularly good at stopping.

for one thing, i spent a good chunk of my time off [building the financial plumbing](https://felipe.lima.gl/2026/05/05/the-balance-sheet-that-lets-me-not-work.html) that would allow me to keep taking time off. that project became [huskly finance](https://huskly.finance/), which i’m still working on in the background.

meanwhile, i was spending more and more of my days building things with ai. which was a lot of fun, right up until i started wondering what, exactly, i was going to do for a living.

## starting over

when you’ve built most of your professional identity around being a software engineer, watching clankers write code better and faster than you can is a bit of a rude awakening. what do you do when the thing you’ve spent most of your adult life getting good at starts to look like a commodity?

after some doom and gloom and a fair amount of soul-searching, i did what any reasonable software engineer going through an identity crisis would do: i bought a bunch of expensive hardware.

## why own my gpus?

i wanted to be able to download a model, tweak it, test something overnight, realize in the morning that i’d screwed something up and run the whole thing again. preferably without having to figure out how much of my weekly quota i’d just blown through. i don’t mind paying per token. i just want to decide what i get to do with it.

exhibit a:

![excerpt from sam mccandlish’s announcement about claude and ai research](/images/2026/12/claude-research-excerpt.png)

[sam mccandlish announcing restrictions on using the next claude opus model for llm pretraining research](https://x.com/Sam_McCandlish/status/2130348692603597277)

needless to say, i’m no longer an anthropic customer.

**access to open models is a free speech issue.**

some of the most impressive software i’ve ever used was built by closed models. i’d still rather spend my time learning how to run open-weight models on hardware i control. once i have the weights on my machine, i can keep running that version even if the company that released it changes its mind tomorrow.

it took me a while to realize that i was working on the same problem twice. first, i wanted to own my time. now i want to own my compute.

## introducing huskly

there’s one small problem with owning expensive gpus. they depreciate just as fast when you’re not using them.

so i started renting them out.

[huskly](https://huskly.ai) is a gpu hosting business i’ve started in seattle. here’s what’s in the first server:

- 2 nvidia rtx pro 6000 blackwell max-q gpus, each with 96 gb of vram
- 32-core amd epyc cpu
- 256 gb of ram
- 3.7 tb of nvme storage

i’ve gone from worrying about token limits to worrying about electricity, cooling and pcie lanes. i’ve also written a surprising amount of software for someone who was worried about never having to write software again.

i listed the machine on [vast.ai](https://vast.ai/) to see if anyone would rent it. here’s what the first week looked like:

![rolling 24-hour rental occupancy rose from about 39% to 85%, with a dip around december 17 and 18](/images/2026/12/rental-occupancy.png)

*huskly’s first server, december 2026. the green line shows the share of gpu time rented over the preceding 24 hours. the dashed line is the average over the period shown.*

on a two-gpu machine, renting one card for an entire day gets you to 50% occupancy. by december 23, the rolling 24-hour figure had reached about 85%, up from 39% a week earlier.

it’s early, and i’m already planning to buy a third gpu. the question i can’t answer from that graph is how many people wanted to rent one when both were taken.

## what’s next?

i’m looking for my first monthly customer. if you’re running batch inference, fine-tuning models or processing a steady stream of audio, images or documents, i’d love to hear how you’re doing it today.

i’m especially curious about the point at which it makes sense to go from paying per token or per hour to renting a dedicated machine. if you’re trying to figure that out too, [shoot me an email](mailto:felipe@huskly.ai) with the model you’re running, roughly how much work you put through it each month and what you’re paying now. i’m happy to run the numbers and tell you which is best.
