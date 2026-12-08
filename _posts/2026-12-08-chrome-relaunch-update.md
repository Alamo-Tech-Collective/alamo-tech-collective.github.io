---
layout: post
title: "That 'Relaunch' Button in Chrome? Press It. 229 Security Fixes Are Waiting."
date: 2026-12-08
categories: [cybersecurity, developer-tools, community]
author: "Alamo Tech Collective"
excerpt: "Google's December 1 Chrome update carries 229 security fixes, and they only protect you once the browser restarts. Here's the two-minute check, straight from Google's own notes."
description: "Google's December 1 Chrome update carries 229 security fixes, and they only protect you once the browser restarts. Here's the two-minute check, straight from Google's own notes."
---

<div class='featured-image-container'>
  <img src="/assets/images/blogs/chrome-relaunch-update/chrome-relaunch-update.jpg" alt="Alamo Tech Collective COMMIT_LOG header: That 'Relaunch' Button in Chrome? Press It. 229 Security Fixes Are Waiting. 229 security fixes, one button. A laptop on a coffee-shop table at dusk showing a browser with a crowded row of tabs and a glowing Relaunch button, beside a steaming coffee cup and a sunset window with palm trees." class="featured-image">
</div>

It's 9 PM at the coffee shop. You've got a research tab, a recipe tab, a "why is my sourdough flat" tab, and about thirty others you swear you're going to read. Chrome hasn't been closed since sometime before Thanksgiving. And somewhere up in the corner, a little prompt has been politely asking you to restart.

You've been clicking "Not now." Totally fair. It's also the one click this week that actually matters.

On December 1, Google [released a Chrome update with 229 security fixes](https://chromereleases.googleblog.com/2026/12/stable-channel-update-for-desktop.html). Here's what that means, and how to get it in about two minutes.

## What Google announced

- **The versions.** Google updated the Stable channel to [158.0.8127.107/.108 for Windows and Mac, and 158.0.8127.107 for Linux](https://chromereleases.googleblog.com/2026/12/stable-channel-update-for-desktop.html). It says the update will [roll out "over the coming days/weeks."](https://chromereleases.googleblog.com/2026/12/stable-channel-update-for-desktop.html)
- **The size.** The update includes [229 security fixes](https://chromereleases.googleblog.com/2026/12/stable-channel-update-for-desktop.html). Each fix is labeled with a severity. By our count of those labels, [21 are Critical, 182 High, 21 Medium and 5 Low](https://chromereleases.googleblog.com/2026/12/stable-channel-update-for-desktop.html).
- **Phones.** Chrome for Android [carries the same security fixes](https://chromereleases.googleblog.com/2026/12/) and arrives through Google Play.
- **Chromebooks.** Google's Chromebook update is [ChromeOS 16868.37.0, which includes browser version 158.0.8127.123](https://chromereleases.googleblog.com/2026/12/), released December 2.
- **Edge.** Microsoft says its December 3 Edge release (version 158.0.4370.61) [incorporates the latest security updates of the Chromium project](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-relnotes-security).

Google also notes that it may [restrict access to bug details "until a majority of users are updated with a fix."](https://chromereleases.googleblog.com/2026/12/stable-channel-update-for-desktop.html) In plain English: the details stay quiet while people update. Updating sooner means you're not the last one holding the old version.

## Do this today (two minutes)

These steps come from [Google's own Chrome Help page](https://support.google.com/chrome/answer/95414).

1. **Open Chrome.** In the top right, select **More**, then **Help**, then **About Google Chrome**. Chrome checks for updates when you open that page.
2. **Look at the version number.** You want 158.0.8127.107 or higher on desktop.
3. **Click Relaunch** if you see it. Google says the browser [saves your open tabs and windows and reopens them](https://support.google.com/chrome/answer/95414), though Incognito windows won't come back. If you'd rather wait, "Not now" applies the update the next time you restart.
4. **On Windows,** Google says to [close all Chrome windows and tabs, then relaunch](https://support.google.com/chrome/answer/95414).
5. **On a Chromebook,** [updating Chrome means updating the Chromebook's operating system](https://support.google.com/chrome/answer/95414).
6. **On Linux,** [use your package manager](https://support.google.com/chrome/answer/95414).
7. **If you can't find the Relaunch option,** Google says [you're on the latest version](https://support.google.com/chrome/answer/95414).

Use Edge instead? Same idea. Open its own update page and restart it. Other Chromium-based browsers push their own updates, so check each one's release notes.

## One detail builders will notice

The credit lines on Google's list are interesting. Counting them in [the release notes](https://chromereleases.googleblog.com/2026/12/stable-channel-update-for-desktop.html), 107 of the 229 fixes are credited to Google, 40 to researchers listing Anthropic, and 28 to "OpenAI Codex Security." Five entries say the reporter was ["assisted by Claude."](https://chromereleases.googleblog.com/2026/12/stable-channel-update-for-desktop.html)

Here's what that does not tell you. The credit lines name who reported a bug, not how they found it. Google doesn't say how many of the other reports involved AI tools, and a company name on a line isn't proof of a method. Treat it as a data point, not a verdict.

## The honest limits

- **No exploitation is flagged, which isn't the same as "none."** Google's notes don't mark any of these fixes as exploited, but the page is a changelog, not a threat report.
- **Updating isn't a force field.** This update covers the browser. Your operating system, extensions and passwords are separate jobs.
- **The Relaunch step is the whole point.** Per Google, the update applies when the browser restarts, so a downloaded update you haven't relaunched into isn't protecting you yet.
- **Rollout is staged.** Google says it rolls out over days or weeks, so you may not see the update immediately. Checking the About page prompts Chrome to look.

## What this means for San Antonio builders

*This section is our opinion, not reporting.*

"Builders" here means anyone who works with tech, including the person everybody texts with "my computer is being weird."

- **Make "restart your browser" the first answer.** It's the cheapest troubleshooting step and the cheapest security step. Say it to the group chat before someone asks.
- **If you run a small shop or office,** send one sentence to your team: open Chrome, go to About, click Relaunch. Check the shared and front-desk computers too, since they're the ones nobody closes.
- **If you build for the web,** stay on the current Chrome when you test. You're the one most likely to have 40 tabs and a dev server open, which makes you the one most likely to skip the restart.
- **Don't over-read the AI credit lines.** They're interesting, but the list doesn't say how the bugs were found. What we can say is the plain stuff: a lot of bugs got fixed, and most of us only have to click one button.

## Come hang out

Want to swap "how do I explain this to my family" stories with other builders? Come to **[Byte Night](https://www.meetup.com/alamotechcollective/events/317553386/)** this Friday, December 11, from 6 to 8 PM CT in the Sky Lounge at 300 N. Main Ave., San Antonio, TX 78205.

This month, Byte Night (the Meetup description calls it "Byte Night: Pitch Edition") is held together with Geeks && and [The Creative Futures II: Belonging](https://www.eventbrite.com/e/the-creative-futures-ii-belonging-tickets-1994607310158), a summit produced by The Down Market. It's free, but [registering on Meetup isn't enough](https://www.meetup.com/alamotechcollective/events/317553386/). You also need to sign up on the [summit's Eventbrite page](https://www.eventbrite.com/e/the-creative-futures-ii-belonging-tickets-1994607310158) with promo code `geek` to get in for free. The summit's pitch competition runs from 4 to 6 PM CT. In the interest of full disclosure, Alamo Tech Collective is one of its sponsors. If you want to take part before Byte Night starts, come early.

## Pitch us a talk

Have a practical trick that saves people time, money or headaches? A 20-minute "update everything in your house" walkthrough? A tool you built for your own family? That's a talk. Our events come from the community, not from sponsors. [Message us on Meetup](https://www.meetup.com/alamotechcollective/events/317553386/) or grab one of us at Byte Night.

Now go. Click Relaunch. Your tabs will be right where you left them.

---

**Alamo Tech Collective**
Building San Antonio's tech community, one event at a time.

*Corrections: If we got something wrong, tell us and we'll fix it here with a dated note.*

## Sources

- Google Chrome Releases. (2026, December 1). *Stable Channel Update for Desktop* (Chrome 158.0.8127.107/.108; 229 security fixes). <https://chromereleases.googleblog.com/2026/12/stable-channel-update-for-desktop.html>
- Google Chrome Releases. *December 2026 archive* (Chrome for Android update, Dec 1; Stable Channel Update for ChromeOS / ChromeOS Flex, Dec 2; Early Stable Update for Desktop, Dec 2). <https://chromereleases.googleblog.com/2026/12/>
- Google Chrome Help. *Update Google Chrome.* <https://support.google.com/chrome/answer/95414>
- Microsoft Learn. *Release notes for Microsoft Edge Security Updates* (Dec 3, 2026 entry). <https://learn.microsoft.com/en-us/deployedge/microsoft-edge-relnotes-security>
- Meetup: Alamo Tech Collective, Byte Night (Dec 11). Time, address, venue, Eventbrite/promo-code requirement and sponsor disclosure as listed on the event page. <https://www.meetup.com/alamotechcollective/events/317553386/>
- The Down Market. *The Creative Futures II: Belonging* (Eventbrite; December 11, 2026). <https://www.eventbrite.com/e/the-creative-futures-ii-belonging-tickets-1994607310158>
