---
title: "Nobody Approved the 3 AM Change. It Almost Ate My Thanksgiving Parade."
number: 5
date: 2026-12-01
description: My network switch updated itself at 3 AM and nearly took the Thanksgiving parade with it. Unscheduled change is still change.
hero: /notes/ln-05/hero.png
heroAlt: "Title card: 03:50 auto-update, 76 s link down, 03:51 share gone, now back in 45 s"
topic: Observability
linkedin: https://www.linkedin.com/posts/kyleprins_my-network-switch-made-a-production-change-share-7533589649647247360-Azjc/
---

You know the outage nobody notices because nothing is technically down? Mine nearly took out the Thanksgiving parade.

The 100th Macy's parade had just been pushed to Saturday by the weather, so the day before Thanksgiving I dropped last year's into Plex to watch instead. Thankfully I'd recorded it off the air with my [HDHomeRun](https://www.silicondust.com/) tuner and antenna in my attic... check them out if you haven't already. It didn't show up. The folder needed a rename before Plex could match it, but that wasn't the real problem. Plex wasn't broken. It was calmly scanning an empty folder every 15 minutes and writing "Target section location does not exist" to a log no human reads.

The Plex Mac mini had lost its connection to the NAS holding the media. One setting saved me: Plex's "Empty trash automatically after every scan" was off. With it on, one of those scans would have wiped the whole library.

## The hunt

My AI pair and I went looking. My first theory was the Mac flipping between Wi-Fi and Ethernet. Wrong. The answer took four logs on three machines, lined up to the second, early Tuesday morning:

- 03:47, Home Assistant sees a firmware update offered for my network switch.
- 03:50:32, the switch installs it on its own and reboots. The NAS loses its link for 76 seconds.
- 03:50:37, file sharing on the NAS restarts with no network to share on.
- 03:51:37, the Mac drops the share. macOS doesn't reconnect it by itself.

No ticket, no change window, no owner. Just a switch being helpful. The same vendor's other gear had rebooted itself around 3 AM three times that month.

## The snag

I work at Splunk, and neither the Mac nor the NAS logs that held the answer were sending anything to my Splunk. So I found it the old way, one box at a time.

Now a small job on the Mac checks the share every minute, remounts it if it's gone and tells Plex to rescan. In testing: back in 45 seconds. The Mac's mount and network logs now go to Splunk, with a once-a-minute heartbeat. I left the switch's auto-updates on. The Mac rides them out now, and Splunk sees it happen.

## Try it in your lab

- Find out what in your network updates itself, and when. Then decide on purpose.
- Look for the setting that would delete your library if storage vanished mid-scan, and turn it off.
- Log a heartbeat: one line a minute saying the thing is there. Silence is easy to search for. An error that never came isn't.

## The day-job version

An auto-update is a change with no window, no ticket and no owner, and the damage landed two hops away. Nothing crossed a threshold. The answer was timestamps from four logs on three machines, which is the whole case for getting logs into one place before the incident.

> Unscheduled change is still change. It just doesn't send a calendar invite.

Does your gear update itself at 3 AM? Tell me whether you let it.

-Kyle
