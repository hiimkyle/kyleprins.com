---
title: "One Floor Lamp Was 20% of My Home Assistant Data"
number: 7
date: 2026-12-15
description: I sent every Home Assistant state change to Splunk with no filters. By bytes, one floor lamp was a fifth of it. Measure before you filter.
hero: /notes/ln-07/hero.png
heroAlt: "Title card: 20% of Home Assistant's data, from one floor lamp"
topic: Data pipelines
linkedin: https://www.linkedin.com/feed/update/urn:li:activity:7538658800518643712/
---

Busy-dad confession. When my AI pair and I hooked Home Assistant up to the Splunk instance in my lab in October, we didn't write a single filter. Every state change in the house goes. The setup plan had a filter step. I put it off until later.

## What I built

Home Assistant has a built-in integration that posts each state change to HEC, the HTTP Event Collector, as a small JSON event with the entity's attributes attached. It all lands in one index.

The first 10-minute sample came to about 2,200 events and 715 KB. Multiply that out and it's roughly 100 MB a day. The chattiest sensors were two that report my network gateway's own CPU and memory percentage. Nothing was wrong with the gateway. Those numbers just never sit still, and every twitch is an event. Over a full day, that pair turned out to be 31% of all events.

So my first note to self said: when it's time to filter, start with the gateway sensors. Obvious, right?

## The snag

Nope. I was counting events. Then I looked at bytes.

The winner was the floor lamp in my office. Its status sensor says one word: "Available". But every update carries about 5 KB of baggage, mostly the lamp's entire feature list, all 14 features from music mode to DIY scenes. The rest is its state three times over, from the cloud, the local network and "overall". About 3,900 updates a day. 1.3% of the events, and 20% of everything Home Assistant sent.

To be fair to HEC, it did exactly its job. It took everything I sent and didn't judge. Judging is my job, and I have judged wrong.

And then, the day after I found the lamp, I raised the index cap from 5 GB to 20 GB. Bigger closet, same lamp.

Six weeks later I checked again. The gateway had gone quiet, its CPU sensor down to about 3% of the data. The lamp had barely changed: about 4,100 updates a day, same 5 KB each, and now 29% of everything Home Assistant sends. The lamp barely got louder. Everything else got quieter.

## Try it in your lab

- Measure real data before you settle on a filter. A guess is cheap until it's wrong.
- Rank your sources by bytes as well as by event count. My lamp barely shows up by count.
- Re-check in a few weeks. Shares move even when the noisy source doesn't.
- Cut the named offender. Home Assistant's filter takes entity names, so one sensor can go without losing a whole category.

## The day-job version

This is the observability volume nobody can explain. A handful of noisy sources drive a big share of the volume. Measure per source before you buy more capacity or start sampling everything.

> Filters are opinions. Get the data before you form one.

What's the noisiest thing in your lab? Run the numbers and tell me in the comments. I bet it's not the one you'd guess.

-Kyle
