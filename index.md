---
title: Repel privacy policy
---

# Repel privacy policy

**Effective date:** 4 December 2026

**Covers:** the Repel Android app (package `com.repel.launcher`), the Repel Windows app and its background service, and the Repel browser add-on for Chrome.
**Contact:** repeltesting@gmail.com

This policy is for people testing Repel. It says what Repel reads, what stays on your devices, and what leaves them. It is not legal advice.

## The short version

- Repel has no account, no sign-in and no analytics.
- Repel has no advertising code.
- Repel does not use cloud AI. Its assistant runs on your phone.
- Your rules, plans, dreams, people and usage stay on your devices.
- Repel has no server. Your phone and computer talk to each other only on your own Wi-Fi.
- A few things do use the internet. They are listed below, in full, for each part of Repel.

The sections "What Repel reads on your phone" to "The phone diary" are about the Android app. The Windows app and the Chrome add-on have their own sections after them.

## What Repel reads on your phone

Repel needs Android's Accessibility permission to work. With it, Repel can see:

- **Which app is on your screen.** This is how Repel knows when a limit applies.
- **Screen element names in a few apps.** In apps Repel has built support for, it reads element IDs and class names, so it can tell a feed from a chat. It does this to remove or block feeds.
- **Some on-screen text, in memory only.** Repel reads the address bar in your browser so it can check the site. In a few apps it reads short labels, such as "r/" community names, so it can spot adult labels. Repel does not save this text.
- **Settings and Brave screens (sideload builds only).** When the protection lock is on, Repel reads the text of Android Settings and Brave screens. It does this to stop you turning protection off. Builds from Google Play do not include this.
- **Screenshots, for adult-content checks.** Repel takes a screenshot of the window on your screen and checks it on your phone. It shrinks the picture, checks it and throws it away. It never stores the picture and never sends it anywhere. This needs Android 14 or later.

Repel also reads:

- **Your calendar (if you allow it).** It reads event times to plan your day and protect your meetings. It reads only. It does not change your calendar.
- **Notification previews (if you allow it).** Repel can read message notifications to count them and show a short preview. It does this on your phone. It keeps previews only briefly.
- **Your location (if you allow it).** Repel uses it for weather and for place rules. Places stay on your phone. The weather part is explained in the table below.
- **Your location in the background (sideload builds only, if you allow it).** Repel uses it for place rules and the Wi-Fi trigger, so a rule can start when you arrive somewhere. Places stay on your phone. Builds from Google Play will not ask for this in the Google Play version of Repel.
- **Which apps are installed.** Repel reads the list of apps on your phone to show them and to block the ones you choose. The list never leaves your phone.
- **Your camera.** Repel uses it only to scan the pairing code for your laptop. It keeps no photos.
- **Wi-Fi and Bluetooth names (if you use those triggers).** They stay on your phone.

## What leaves your phone

| What | Where it goes | Why |
|---|---|---|
| Your rounded location | Open-Meteo (api.open-meteo.com) | To show the weather. Repel rounds the position to two decimals, about 1 km. Open-Meteo also sees your IP address. |
| The on-device model file (about 640 MB, optional) | Downloaded from Hugging Face | To run Repel's assistant on your phone. Repel sends no prompts. It checks the file against a fixed SHA-256 fingerprint and refuses anything that does not match. |
| Filter lists | Downloaded from GitHub (raw.githubusercontent.com), EasyList (easylist.to) and jsDelivr (cdn.jsdelivr.net) | To block ads, distracting parts of sites, and adult sites in Repel's browser. Repel sends nothing about you. |
| A service-status file | Downloaded from `https://repel-ui.github.io/messaging-status.json` | To learn whether a messaging feature has been paused. See the note below. |
| Web pages you open in Repel's browser | The sites you visit | A browser sends normal web requests. The sites you visit get your address, searches and cookies, as in any browser. Their own policies apply. |

When Repel downloads something, the provider can see normal network details, such as your IP address and the time. Repel adds no account, ID or personal data to these requests.

**Service-status file.** Sideload builds can fetch this file. The request is a plain GET with no ID, no account and no data about you. It runs when you open the Social messages page, and about once a day in the background. In a build where no messaging service is included, that page is hidden and the background check is switched off, so the file is not fetched.

**Messaging web clients.** Some builds of Repel can open services such as Instagram or Facebook inside Repel. These are included only in builds that list them as shipped, and they are off in the test builds we send to friends. When you use one, you are using that service's own website. Its policy applies to what you do there. Builds from Google Play do not include these.

**X Chat.** Code for X Chat exists in Repel, but it is not active in any build that is shipped. This policy will be updated before it is.

**Reports.** Repel does not send crash reports or usage reports. See "The phone diary" below.

## Laptop pairing

If you pair Repel with the Repel laptop app, your phone and laptop talk to each other directly over your local Wi-Fi network. Pairing uses a code you scan, and the link is encrypted. Both devices must be on the same network. This traffic never goes through the internet or any Repel server. Repel has no server.

## The phone diary

Repel keeps a short diary on your phone so you can report a problem. It holds the time, which app was in front, the kind of decision Repel made, and, for websites, only the site name (for example `example.com`), never the full address or page. It holds no message text and no page text. It keeps seven days, up to about 5 MB. If Repel crashes, the diary notes the error type and a few code locations.

The "Something's wrong" button in the Repel protection notification adds a flag, and an optional note you type, to the diary. It does not send anything. Repel has no share or upload button for the diary. To remove it, use **Settings, Advanced, Clear diary**, or uninstall Repel.

## What stays only on your phone

Rules, limits, sessions, usage totals, plans, dreams, people, saved places, streaks, settings and backups you save are stored on your phone. Repel does not upload them. Backup files are not encrypted. Keep them somewhere private.

## The Windows app

The Windows app has two parts: the app you see, and a background service that runs as part of Windows (as the SYSTEM account) so that your rules keep working when the app is closed.

What it reads and keeps, on your computer only:

- **Which sites you visit, by site name.** The Chrome add-on tells the service the site name (for example `example.com`) of each page you open, so the service can apply your rules. The service keeps time spent per site, per hour, for your stats. It does not keep full page addresses or page content.
- **The names of running programs**, so program rules can apply. Repel reads only the program names, not what they show.
- **Your rules, limits, sessions and settings.** They are stored in Repel's data folder on your computer.
- **A service log** with times, errors and decisions, capped at 1 MB. It holds no page addresses or page text.

What leaves your computer:

- **Nothing goes to the internet from the Windows app or the service.** Repel has no server and sends no analytics or crash reports from Windows.
- **Your phone, if you pair it.** See "Laptop pairing" above. The link stays on your local network and is encrypted.
- **Browser settings.** To keep the add-on in place, the installer and the service set Chrome policies on your computer. These policies tell Chrome to install the Repel add-on from the Chrome Web Store (`clients2.google.com`), the normal Chrome update address. Chrome itself makes that request.

To delete the Windows data, uninstall Repel from Windows Settings. The uninstall removes the program, the service and the browser policies it set. If the folder `C:\ProgramData\Repel` is still there afterwards, you can delete it; it holds your rules and stats. If protection waits are on, they still apply before the uninstall is allowed.

## The Chrome add-on

The add-on works with the Windows app. It asks the Repel service on your computer what to do with each page, and it shows Repel's pages (the new tab page, the dashboard and the "held" page).

What it reads:

- **The address of each page you open.** The add-on sends it to the Repel service on your computer, over Chrome's local "native messaging" link, so your rules can apply. It does not go to the internet.
- **Images on the page, for adult-content checks.** The add-on checks images with a small model that runs inside your browser. The picture never leaves your computer and is not stored.
- **Page text labels**, in memory only, to spot adult labels. Not stored.
- **Your searches from the new tab page.** They go to the search engine you chose in Chrome, as any search does.

What it keeps: your add-on settings, a list of adult sites that ships with the add-on, and a short queue of service reports (below), all in Chrome's storage on your computer.

What leaves your computer:

| What | Where it goes | Why |
|---|---|---|
| An anonymous service report | A Google Form owned by the Repel developer (`docs.google.com`) | When the Repel service stops answering, the add-on keeps blocking adult sites and sends a short report so the developer can fix the problem. The report holds only: "service down" or "service back", an error type, how long it was down (in rough steps), the add-on and service versions, the edition, a random install number made by the add-on, and the time to the minute. It holds no page address, title, rule, user name or computer name. At most 5 reports a day are sent. Google also sees your IP address, as with any web request. |

To remove the add-on's data, uninstall the add-on, or uninstall Repel from Windows (which removes the add-on).

## Your choices and deleting your data

These points are for the Android app. The Windows app and the add-on sections above say how to remove their data.

- You can turn off weather, calendar, notification and location permissions in Android Settings. Features that need them stop.
- You can skip the model download.
- You can clear the phone diary any time.
- **To delete everything, uninstall Repel.** This removes all Repel data on your phone. If protection or strict mode is on, you need to leave it first, and its waits still apply. Backup files you saved elsewhere, and anything a provider above already received, are outside Repel's reach.

## Children

Repel is for people aged 13 and over, from teenagers to adults. It is not made for children under 13, and we do not knowingly collect data from children under 13. Repel collects no personal data from anyone, but if you think a child under 13 sent us something (for example by email), write to us and we will delete it.

## Changes

If this policy changes, the new date will appear at the top and the in-app link will open the new text.

## Contact

Questions, or a request about your data: repeltesting@gmail.com
