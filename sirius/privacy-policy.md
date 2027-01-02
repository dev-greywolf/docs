---
layout: doc
title: "Sirius — Privacy policy"
heading: "Sirius — Privacy policy"
description: "What Sirius saves on your computer, what leaves it, and how to stop that."
icon: /sirius/icon.png
---

_Last updated 2 January 2027_

The same facts are in the browser, under Menu → Privacy policy.

## In short

Sirius is a web browser that does not collect anything about you. There is no
Sirius account, no server, no ads, no usage statistics and no crash reports.
What it saves stays on your computer.

## What stays on the computer

- The addresses you visited, your bookmarks, open tabs and list of downloads.
- Cookies, storage and cached files of the sites you open.
- Passwords you chose to save, and the sites where you said never to save one.
- Names, emails, phone numbers and addresses you saved for filling in forms.
- Your settings, site permissions, workspaces, ad blocking choices and local
  names.
- API requests you saved, with their names, folders, headers and contents. They
  can hold secret keys.
- Which sites you used in the last 45 days, and which ones only passed you
  along to another site. Sirius needs this to delete the data of hidden
  trackers. It is off when "Visited addresses" is off.
- The result of your last internet speed test.
- The picture you chose for the new tab page, as a smaller copy without hidden
  details such as the place of a photo.

Saved passwords, form details and the key for AI agents are encrypted by your
operating system, for your user account. The rest is not encrypted by Sirius,
so someone who can open your user account can read it. You can also lock your
saved passwords with Windows Hello, or with a PIN or password. Windows checks
your face, finger or Windows PIN itself. Sirius never sees them, and only gets
the answer.

You choose what is remembered in Settings, under "What is saved".

## Private windows

A private window keeps no history, cookies or site data after you close it.
Files you download and bookmarks you add there do stay. Sites, your internet
provider and your employer can still see what you do.

## What leaves the computer

- **Sites you open** get what every browser sends, such as your IP address and
  the kind of browser. They have their own privacy policies.
- **Search engines** get what you search for. Suggestions while you type come
  only from your own computer.
- **Ad blocking lists** are downloaded from easylist.to,
  ublockorigin.github.io, pgl.yoyo.org, jsdelivr.net and
  githubusercontent.com. Turn off "Block ads and trackers" to stop this.
- **Dangerous sites** — a list of them is downloaded from jsdelivr.net, about
  twice a day. Your computer checks the sites you open, so nobody learns which
  ones they are. Turn off "Warn before dangerous sites" to stop this.
- **Updates** — Sirius asks github.com for the newest version, about every six
  hours, and downloads it from there. You can turn this off on the page "What's
  new".
- **The internet speed test** runs with Cloudflare, only when you start it.
- **Spelling check** — Electron, the software Sirius is built on, may download
  word lists from a Google server. What you type is not sent.
- **Location** — if you allow a site to know your location, Electron may ask
  your operating system or a Google service for it.

The servers for lists, updates and the speed test see your IP address, but not
which sites you visit.

Read aloud uses the voices of your computer. The text of the page is not sent
anywhere.

To stop all of this at once, turn on "Block the internet" in Settings, under
"Protection". Only servers on your own computer can be opened then.

## AI agents

This is off until you turn it on. An AI app that you connect can then read and
use the sites you allow. What it reads can go to the company behind that app,
and their privacy policy applies. Sirius asks before an agent uses a new site,
unless you turn that off.

## Permissions

A site gets your camera, microphone, location and the like only after you say
yes. You can change every answer, or block one for all sites, on the
Permissions page. Sirius itself uses your screen and microphone only when you
take a screenshot or record a video, and these files stay on your computer.

## Deleting your data

Use "Clear browsing data" in the menu. Bookmarks are deleted on their own page.
Removing Sirius keeps this data, so that it is there if you install it again.
To delete all of it, delete the folder shown on the About page.

## Children

Sirius is not directed at children and knowingly collects nothing from anyone.

## Changes and contact

A change to this policy comes with a new version of Sirius and a new date above.
Questions: developer.greywolf@gmail.com
