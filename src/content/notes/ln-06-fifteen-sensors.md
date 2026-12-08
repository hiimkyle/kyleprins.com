---
title: "Nothing Was Below 20%. Fifteen Sensors Were Already Dead."
number: 6
date: 2026-12-08
description: My new low-battery alert found nothing below 20% on day one. Fifteen sensors had already gone silent. Alert on silence, not only on thresholds.
hero: /notes/ln-06/hero.png
heroAlt: "Title card: below 20%: none, not reporting: 15, coin cells: 30%, then gone"
topic: Observability
linkedin: https://www.linkedin.com/feed/update/urn:li:activity:7536187865718980609/
---

My house's old low-battery alert had been switched off since 2022. It pointed at a phone I'd retired, and it had no message text. So the best case was a blank push to a phone nobody carries. Peak monitoring.

In October my AI pair and I finally rebuilt it.

## One label, two alerts

Home Assistant has labels, so I put a "Battery watch" label on 34 device batteries. Phones, tablets and watches stay off the list on purpose. A helper holds the threshold, 20%, so I can change it in the UI without touching the automations.

Two automations read that label. One pushes the moment a battery crosses below 20%. The other runs at 6 pm, sends a digest to two of our phones, and stays quiet when there's nothing to say. Tapping either one opens a Batteries page: what needs attention at the top, then every watched battery, lowest first.

## Fifteen, sort of

When it went live, nothing was below 20%. Great news, right?

Nope. Fifteen labelled devices weren't reporting at all. Among them were leak sensors, soil sensors and two thermostat room sensors. The thermostats couldn't see those rooms. Apple Home was showing the leak sensors as "No Response".

And one was a plug-in Wi-Fi gadget. It had a battery sensor, so it got the label. It does not have a battery.

The real lesson came from the coin cells. Zigbee coin-cell sensors often read 30% one day and drop off the network the next. They don't fade politely through 20%... they just stop. A percentage alert alone would have missed every one of them.

That's why the digest has a second line: "Not reporting, probably dead", for any watched battery that's been unavailable for over an hour. Why only an hour? A Home Assistant restart resets the "unavailable since" clock, so a longer window could keep starting over and never fire.

## Try it in your lab

- Check when each battery device last reported, not what it last said.
- Add a "not reporting" check next to every threshold alert you already have.
- Put your battery devices behind one label or group, so a new sensor joins the alerts the day you add it.

## The day-job version

A threshold alert only fires on data that arrives. The log source that stops sending and the agent that dies quietly both look exactly like "everything's fine". So the Splunk instance in my lab now has the same rule for the whole house: if Home Assistant sends nothing for 15 minutes, my phone hears about it.

> The scariest battery reading isn't 5%. It's no reading at all.

What's quietly dead in your house right now? Go look, then tell me your count in the comments.

-Kyle
