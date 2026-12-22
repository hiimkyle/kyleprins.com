---
title: "Year in Review: I Graded My Own Homework"
number: 8
date: 2026-12-22
description: Seven Lab Notes in, I went back to see which fixes were still fixed. Some passed. The batteries need to see me after class.
hero: /notes/ln-08/hero.png
heroAlt: "Title card: 3 AM share, pass with an asterisk. Record player, fail. Floor lamp, 20 to 31 percent. Batteries, see me."
topic: Year in review
linkedin: https://www.linkedin.com/feed/update/urn:li:activity:7541288628032045056/
---

Every year-in-review post is a highlight reel. I was going to write one too. Then I made the mistake of checking.

Fair warning: my lab's "year" started on October 26.

## Where we were

Home Assistant was three releases behind and carrying 1,775 dead entities. The config that runs my house wasn't in git. The low-battery alert had been off since 2022. And the Splunk instance in a Splunk employee's house wasn't getting a single event from Home Assistant. [Decorative](/notes/ln-01-mac-minis-heating-the-room/), I called it. That was generous.

## What we built

Eight weeks, seven Lab Notes and one very patient AI pair later:

- **The house got a cleanout.** [1,775 dead entities went down to 2](/notes/ln-02-1775-things/) in October, and Home Assistant got its updates.
- **Changes have a paper trail.** The config lives in git, more than 180 commits so far. The AI pair works [on a leash](/notes/ln-04-ai-refactor-leash/).
- **Splunk has a job.** More than 12 million Home Assistant events since October 29, plus the gateway, the NAS and the Plex Mac. 13 dashboards, and alerts that reach my phone.
- **Silence sets off an alarm.** [Dead sensors](/notes/ln-06-fifteen-sensors/) get flagged, and so does Home Assistant going quiet.

## The report card

Then I went back to see which fixes were still fixed.

**The 3 AM share drop: pass, with an asterisk.** The Mac has checked [its connection to the NAS](/notes/ln-05-3am-change/) every minute since the day before Thanksgiving. More than 38,000 checks, and the share was there for every one. Which also means the auto-reconnect hasn't had to do its job for real yet.

**The record player: fail.** In [The WAF Report](/notes/ln-03-waf-report/) I bragged about turning the amp off after 30 idle minutes. It was also turning it off while we were listening. Three times on December 14 alone. It only knew about music it had started itself, so a phone streaming to the same speaker looked like silence. Patched December 19 to give the amp three hours before it judges. A long enough phone session could still trip it.

**The leash: needs improvement.** Last week we renamed a few scripts. We checked that the buttons were still there. Nobody pressed one. At bedtime, "Hey Siri, goodnight" did nothing. Fixed, and it worked the next two times we used it. I checked.

**The floor lamp: incomplete.** It was [20% of my Home Assistant data](/notes/ln-07-floor-lamp-20-percent/) in October. Today it's 31%. I told you all to cut the named offender. I have not cut the named offender.

**The batteries: see me after class.** The alert works beautifully. Every evening at 6 it tells two phones which sensors have gone quiet. It started with 15. One never had a battery, four came back, and two more have died since. The other ten? Still dead. Same ten, every night, for eight weeks. I built a very reliable system for ignoring batteries.

## Try it in your lab

- Pick one fix you're proud of and prove it still works. Don't remember. Look.
- After a rename, press the button. Seeing it isn't testing it.
- Find the alert you swipe away every day. Fix the thing or delete the alert.

## The day-job version

The detection you tuned in spring is a claim until someone re-tests it. Put a re-check date on every fix. Splunk can hold the evidence, but somebody still has to look.

> "Fixed" is a claim. Go check.

What did you fix this year that you'd bet is still working? Check first, then tell me in the comments. I'll be buying batteries.

Merry Christmas and Happy holidays.

-Kyle
