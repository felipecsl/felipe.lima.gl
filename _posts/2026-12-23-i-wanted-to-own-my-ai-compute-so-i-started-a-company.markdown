---
layout: post
title: "I Wanted to Own My AI Compute, So I Started a Company"
date: 2026-12-23 13:55:00 -0800
comments: true
categories:
---

A little over a year ago, I quit my job in tech without a clear plan for what I’d do next. I knew I wanted to take a break, spend time with my family and then decide.

I’d be lying if I said it was easy. After almost 20 years of working pretty much nonstop, it turns out I’m not particularly good at stopping.

For one thing, I spent a good chunk of my time off [building the financial plumbing](https://felipe.lima.gl/2026/05/05/the-balance-sheet-that-lets-me-not-work.html) that would allow me to keep taking time off. That project became [Huskly Finance](https://huskly.finance/), which I’m still working on in the background.

Meanwhile, I was spending more and more of my days building things with AI. Which was a lot of fun, right up until I started wondering what, exactly, I was going to do for a living.

## Starting over

When you’ve built most of your professional identity around being a software engineer, watching clankers write code better and faster than you can is a bit of a rude awakening. What do you do when the thing you’ve spent most of your adult life getting good at starts to look like a commodity?

After some doom and gloom and a fair amount of soul-searching, I did what any reasonable software engineer going through an identity crisis would do: I bought a bunch of expensive hardware.

## Why own my GPUs?

I wanted to be able to download a model, tweak it, test something overnight, realize in the morning that I’d screwed something up and run the whole thing again. Preferably without having to figure out how much of my weekly quota I’d just blown through. I don’t mind paying per token. I just want to decide what I get to do with it.

Exhibit A:

![Excerpt from Sam McCandlish’s announcement about Claude and AI research](/images/2026/12/claude-research-excerpt.png)

[Sam McCandlish announcing restrictions on using the next Claude Opus model for LLM pretraining research](https://x.com/Sam_McCandlish/status/2130348692603597277)

Needless to say, I’m no longer an Anthropic customer.

**Access to open models is a free speech issue.**

Some of the most impressive software I’ve ever used was built by closed models. I’d still rather spend my time learning how to run open-weight models on hardware I control. Once I have the weights on my machine, I can keep running that version even if the company that released it changes its mind tomorrow.

It took me a while to realize that I was working on the same problem twice. First, I wanted to own my time. Now I want to own my compute.

## Introducing Huskly

There’s one small problem with owning expensive GPUs. They depreciate just as fast when you’re not using them.

So I started renting them out.

[Huskly](https://huskly.ai) is a GPU hosting business I’ve started in Seattle. Here’s what’s in the first server:

- 2 NVIDIA RTX PRO 6000 Blackwell Max-Q GPUs, each with 96 GB of VRAM
- 32-core AMD EPYC CPU
- 256 GB of RAM
- 3.7 TB of NVMe storage

I’ve gone from worrying about token limits to worrying about electricity, cooling and PCIe lanes. I’ve also written a surprising amount of software for someone who was worried about never having to write software again.

I listed the machine on [Vast.ai](https://vast.ai/) to see if anyone would rent it. Here’s what the first week looked like:

![Rolling 24-hour rental occupancy rose from about 39% to 85%, with a dip around December 17 and 18](/images/2026/12/rental-occupancy.png)

*Huskly’s first server, December 2026. The green line shows the share of GPU time rented over the preceding 24 hours. The dashed line is the average over the period shown.*

On a two-GPU machine, renting one card for an entire day gets you to 50% occupancy. By December 23, the rolling 24-hour figure had reached about 85%, up from 39% a week earlier.

It’s early, and I’m already planning to buy a third GPU. The question I can’t answer from that graph is how many people wanted to rent one when both were taken.

## What’s next?

I’m looking for my first monthly customer. If you’re running batch inference, fine-tuning models or processing a steady stream of audio, images or documents, I’d love to hear how you’re doing it today.

I’m especially curious about the point at which it makes sense to go from paying per token or per hour to renting a dedicated machine. If you’re trying to figure that out too, [shoot me an email](mailto:felipe@huskly.ai) with the model you’re running, roughly how much work you put through it each month and what you’re paying now. I’m happy to run the numbers and tell you which is best.
