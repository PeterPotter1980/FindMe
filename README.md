# FindMe

> **Provided as is, with no support.**

## What's new in 3.9.10

- Windows "Update now" now replaces a connection that stalls or drops and carries on where it stopped, and shows how far the download is.
- A name is no longer taken from a machine-translated Reddit page ("Travis dating" reads as "Travis dater" in Norwegian).
- If "Update now" stalls on your current version, download FindMe.exe from this page, close FindMe, and replace the file.

## Earlier: 3.9.9

- Optional proxy for scans (AI Engine > Proxy for scans). While it is on, nothing connects around it. Use socks5h:// for the full scan; with http://, pages found during a scan are not read. Mail and the AI sign-in helper are off while it is on.
- Username site filter: pick which categories and countries to check. A filtered scan says how many sites it skipped.
- A "This is mine" button for email addresses the scan found.
- Android: releases are now signed with the FindMe release key. Your installed copy updates normally, with no reinstall.

## Earlier: 3.9.8

- People-search pages that may belong to someone with the same name are still listed, but no longer count toward the graph, timeline, scores, summary, photos or phone numbers.
- A paid search service that is out of credit is no longer called again during the scan, and the scan says so.
- Links you add by hand now appear in the removal tracker.
- Location matching: Kansas City, Missouri no longer counts as Kansas.

## Earlier: 3.9.6

- **Other people's pages stay out of your report:** a people-search page that lists everyone with your name, or one about someone with your name in another place, no longer adds relatives, addresses, ages or suggested searches to yours. It still shows in Removals so you can check it.
- **Removals tells you when a link is a search page:** open it and copy your own entry's link, because opt-out forms refuse the search page itself.
- **Clearer cards when you scan without an email:** they say no email was typed and name the addresses the scan checked by itself.

## Earlier: 3.9.4

- **Faster, cleaner username scans:** 79 site checks that only ever blocked or failed in our tests are gone, and so is one that reported an account for any name.
- **One new site:** Instructure Community.
- **Retrying failed sites** on an older saved scan picks the right ones after this change.

## Earlier: 3.9.3

- **Approve all your removal letters in one tap**, then go straight to Send. No more pressing Looks good 100 times.
- **Send can no longer get stuck out of reach on a phone**, and you can switch apps while a big batch goes out.

## Earlier: 3.9.2

- **Update now works on Android:** you can leave the app while it downloads, it shows progress, and it says what went wrong if it fails. On 3.9.1 or older, download the new APK from the Releases page this once.

## Earlier: 3.9.1

- **A cleaner report screen:** the scan output is folded behind a **Scan details** link, which shows how many sources failed.

## Earlier: 3.9.0

- **Your photos:** At a Glance now links to free photo searches, so you can look for copies of your profile pictures, such as on a fake account.

## Earlier: 3.8.0

- **At a Glance:** every report opens on a plain-language summary of what needs attention and what to do, with an urgent warning if password-stealing malware is on record. It says "Not checked" rather than "Nothing found" when a source did not answer.

## Earlier: 3.7.3

- **Fewer strangers who share your name:** pages on other countries' domains and profiles that only match your name are now listed as Unverified. A shared name in your own country can still get through, so check each result.

## Earlier: 3.7.2

- **Fewer results from the wrong place:** when you type a location, finds that point to another state or country are listed as Unverified leads, and the weekly check no longer adds far-off listings on its own. It reads places from page text, so it can miss some or hold back a real one.

## Earlier: 3.7.1

- **Cleaner auto-pivot:** it no longer chases mail-report addresses, pieces of web addresses or a lone first or last name. Re-run earlier scans, especially of Yahoo addresses.

## Earlier: 3.7.0

- **Weekly check** (Windows, off by default): searches people-search sites again, checks for broker replies and tells you what is due, even when FindMe is closed. It never sends anything.

## Earlier: 3.6.0

- **Better removal requests:** add up to 3 other emails, phones and addresses so brokers can match your records.
- **Remove any page you find:** paste its link into the Removal Center.
- **Brokers relist:** confirmed removals come due again after 60 or 90 days. You review and send.
- **Progress report:** download what was sent and where it stands.

## Earlier: 3.5.0

- **Finished scans always build their dossier**, even if the app misses the completion signal. Saved results can be rebuilt without scanning again.
- **Smarter auto-pivot:** searching your first+last username with your name also checks the initial+last form (jordanmercer also checks jmercer), with fewer junk and wrong-person leads.
- **New dossier tools:** exclude and restore findings, snapshot evidence with SHA-256 hashes, compare two scans, and retry sources that failed.
- **More public sources**, better photo and phone evidence, fewer false identity matches, and interface and accessibility fixes.

Android: installs as an update over earlier releases. Photo and phone extraction from some web pages is not available on Android yet.

Check what is publicly findable about yourself, see how sure the app is about each result, and ask sites to take your information down. Runs on Windows and Android.

**[Download the latest release](https://github.com/PeterPotter1980/FindMe/releases)**

**[See it in pictures](docs/TOUR.md)** ([PDF](docs/FindMe-Tour.pdf))

**[Read this guide as a PDF](docs/FindMe-User-Guide.pdf)** (this page plus the in-app Guide, terms and legal notice, for offline reading)

![At a Glance: the plain-language summary](docs/img/at-a-glance.png)

*Every screenshot on this page comes from an invented person, "Jordan Mercer" for demonstration purposes.*

## Contents

- [Why and What This Is](#why-and-what-this-is)
- [Why the source is not public](#why-the-source-is-not-public)
- [Get the FREE API Search Keys](#get-the-free-api-search-keys)
- [Features](#features)
- [Install](#install)
- [First run](#first-run)
- [Workstation UI and Color Themes](#workstation-ui-and-color-themes)
- [Scanning and Seeds](#scanning-and-seeds)
- [Scan Runs](#scan-runs)
- [Modules](#modules)
- [Dossier](#dossier)
- [Photos](#photos)
- [Removing your information](#removing-your-information)
- [Pivots](#pivots)
- [Cases and exports](#cases-and-exports)
- [API keys](#api-keys)
- [AI features](#ai-features)
- [Android](#android-1)
- [Privacy and storage](#privacy-and-storage)
- [Troubleshooting](#troubleshooting)
- [Glossary](#glossary)
- [Responsible use](#responsible-use)
- [License](#license)
- [Credits](#credits)

## Why and What This Is

Lots of people-search services show you a teaser, then want money or an account. FindMe started as a personal project to put free public sources into one easy search.

It shows what can be found about you, says how sure it is, tells you what to do in plain English, and writes the removal requests for you to send. It runs on your own device. It uses its own code, and owes a lot to the open-source tools listed in [Credits](#credits).

The app still asks outside websites and public databases for information, and can use outside search services and an AI provider if you choose them.

## Why the source is not public

FindMe is free, and I am not trying to make money from it. I keep the code private so that everyone gets every feature, without handing a ready-made starting point to a stalker or anyone else who wants to change it into something worse.

It is not a perfect lock, and no tool can check why someone is searching. It is one step that makes misuse harder, and I will not apologize for taking it.

If that bothers you, you are free to pay a subscription service instead. They will not give you their code either.

## Get the FREE API Search Keys

**The app works without keys, but its web results are much better with them.** If you skip this, expect to miss people-search listings, social profiles, addresses and phone numbers that are out there.

- **Without a key,** the app has to read ordinary search-engine result pages, the way a browser does. Search engines often block the request, show a captcha, or send back a thin page from automated scans. When that happens, you get few results or none, even though the information exists.
- **With a key,** the app asks the search service through its official API. It gets the full list of results, reliably.
- **Stack free keys,** because each service has its own index of the web. A page one of them misses, another may have.

In one test scan, searching a single email address returned **40 links from the keyed services and 1 from the free search engine**. Your numbers will differ, and not every link turns out to be about the person.

All of these services have a free tier, and none of them require a payment method to sign up. **[Get your keys and add them](#api-keys)** before your first serious scan. Until you add a search key, the scan screen reminds you.  Do not blame the tool for not getting results if you have not gotten the keys.

## Features

| Area | Definition |
| :-- | :-- |
| Search | Email, username, name, location, phone, link, photo or document, alone or together |
| Coverage | 15 scan modules, about 460 to 4,200 username sites, 28 passive email account checks, about 160 people-search sites checked and 1,300+ brokers in the removal list |
| Auto-pivot | Searches what it finds, round after round, and shows the chain |
| Evidence | Every finding graded Confirmed, Corroborated or Unverified |
| Report | Plain-language summary, profile, exposure risk, timeline, connection graph, photos, exports |
| Removals | Letters for data brokers, sent from inside the app, with a tracker |
| Cost | No account or subscription needed. [Free API keys](#api-keys) are optional but strongly recommended. AI is optional |

## Install

### Windows

1. Download `FindMe.exe` from [Releases](https://github.com/PeterPotter1980/FindMe/releases).
2. Double-click it. It starts on your PC at `http://127.0.0.1:8765` and opens in your web browser.

The program has no window of its own: the browser tab is the app. Press **Quit** in the top bar to close it. If you just close the tab, FindMe exits by itself about two minutes later, unless a scan or an email send is still running. Cases are saved in a `runs` folder beside the program, so keep it somewhere permanent. Error messages go to `findme.log` in the same place.

### Android

1. On your phone, download `FindMe-android.apk` from [Releases](https://github.com/PeterPotter1980/FindMe/releases).
2. Open it and allow installs from your browser or files app if asked.

Needs Android 8 or newer on a 64-bit phone, which covers nearly all recent ones. Everything runs on the phone: no PC, server or Termux.

### Updating

FindMe checks GitHub about once a day for a newer release and shows a banner with the release notes. Press **Updates** in the top bar to check by hand. The check is one anonymous request to GitHub and can be switched off in the Guide (Legal tab).

- **Windows:** **Update now** downloads the new `FindMe.exe`, checks it against the SHA-256 GitHub published (the release `digest`), closes FindMe, swaps the file (the old one is kept as `FindMe.exe.old`) and starts the new one. It refuses while a scan, email send or AI task is running.
- **Android:** **Update now** downloads the new APK, checks the checksum and that it is an update for this app, then opens the system installer. The first time, Android asks you to allow FindMe to install updates. The new APK must be signed with the same key as the installed one, or Android refuses it.
- If a release has no checksum, the banner only links to the release page.

## First run

A notice appears first, covering lawful use, what leaves your device and what stays. Read it. Tick the box to continue. Built-in help (**Guide**) with tabs for what is scanned, people terms, scoring terms, scan terms, AI sign-in and legal use.

![Legal notice](docs/img/notice-legal.png)

The bar at the top switches between **Scan, Dossier, Photos, Removals, Pivots, Cases** and **Guide**, alongside **Live Telemetry**, module count, **Sessions** (saved cases), the **Color Theme** selector (**Carbon Amber**, **Tactical Blueprint**, **Oxide Jade**, **Foundry Daylight**, **Vellum Spec**), **Updates**, **?** (keyboard shortcuts) and **AI Engine** (settings and keys). On narrow screens and Android, the navigation moves to a bottom bar.

![Empty start screen](docs/img/home-empty.png)

## Workstation UI and Color Themes

Version 3.4.0 has been modified to have an **Analyst Workstation** interface: grid workspace with borders, tabular counters, and a less cluttered navigation across desktop and Android.

- **Desktop command bar and mobile bottom bar:** Switches between **Scan, Dossier, Photos, Removals, Pivots, Cases** and **Guide**, with **Live Telemetry**, active module count, **Sessions**, the **Theme** selector, **Updates**, **?** (keyboard shortcuts) and **AI Engine**.
- **Persistent theme selection:** Your theme is saved in browser `localStorage` (`osint_theme`) and updates UI surfaces, status-bar metadata (`#meta-theme-color` on Android), charts, and the Entity Graph automatically.

| Theme | Surface Palette | Accent | Best For |
| --- | --- | --- | --- |
| **Carbon Amber** (default) | Warm carbon (`#141413` / `#20201E`) | Industrial amber (`#F0943A`) | Low-glare extended analysis |
| **Tactical Blueprint** | Deep gunmetal (`#0D1014` / `#161B22`) | Steel blue (`#58A6FF`) | High-contrast technical dark mode |
| **Oxide Jade** | Obsidian (`#101214` / `#191C20`) | Precision jade (`#2BD49B`) | Night telemetry |
| **Foundry Daylight** | Dark command bar (`#16181D`) over light grid (`#EAEEF4` / `#FFFFFF`) | Cobalt blue (`#0F56D9`) | Bright offices and daytime use |
| **Vellum Spec** | Dark command bar over technical paper (`#F2EFE9` / `#FAF8F4`) | Vermilion (`#AE2912`) | Print-like drafting contrast |

## Scanning and Seeds

![Scan setup with Deep and automatic pivot selected](docs/img/setup.png)

Each category is called a seed. Use one or more. Each seed switches on the modules that can use it, and the rest stay idle. More seeds usually means fewer wrong matches, because the app has more to compare against. In other words, enter all the info you already know to get the best results.

| Field | Notes |
| :-- | :-- |
| Smart Omni-Seed Input | Paste an email, @handle, phone number, URL or "Full Name, City ST" and press **Classify & Add** to sort it into the right field. |
| Email address | Account, breach, PGP, domain and web checks. |
| Username / handle | Username, fediverse, profile, breach and web checks. |
| Full name | Name, broker, web and public-record searches. |
| Location | Narrows name results and helps separate people who share a name. |
| Phone number | Carrier and region data plus web searches. |
| Profile / media / archive URL | Reads the page, its metadata and archived copies. |
| Numbers your username or name may end in (optional) | A birth year or lucky number. Auto-pivot also searches your username and your first and last name plus each number (jroe becomes jroe1990, Jane Roe becomes janeroe1990), as a handle and at Gmail. It does nothing without a username or a two-part name, and with auto-pivot off the results wait in **Pivots**. |
| File (image, PDF, DOCX, video, up to 25 MB) | Reads hidden data such as camera, time, GPS and document author. |

### Depth

| Depth | Username sites checked | Use it when |
| :-- | --: | :-- |
| Quick | about 460 | You want a first look. |
| Standard | about 1,500 | Everyday use. |
| Deep | about 4,200 | You want the widest sweep and can wait. |

### Auto-pivot

A pivot uses something the scan found (a handle, email, phone or domain) as the next thing to search. With a username, the name plus each of your numbers is searched as a handle and at Gmail. Two other suggestions are never run on their own: that name at Gmail, and longer handles or addresses seen in the results. An email address guessed from your name is never searched on its own, because it may be a stranger's: run it from the Pivots list if it is yours.

| Setting | Definition |
| :-- | :-- |
| Automatic: follow leads until nothing new | The default. Follows strong and medium leads, up to 8 rounds. |
| Off (Manual) | One round only. You choose pivots yourself afterwards. |
| Depth 1: High-Confidence | One extra round on strong leads. |
| Depth 2: High-Confidence Chain | Two extra rounds on strong leads. |
| Depth 1: High + Handle Permutations | One extra round, also taking medium-strength leads. |
| Depth 2: High + Medium | Two rounds, stops early when nothing new appears. |
| Depth 3: High-Confidence Chain | Three rounds on strong leads, stops early when nothing new appears. |

With only an email, automatic pivoting also tries the name before the `@` as a username, if it is at least 6 characters and is not a shared mailbox such as `support`. Made-up variations of a handle are never run automatically; you can run them yourself from **Pivots**.

Automatic pivots can still follow a lead that belongs to a different person with a similar name. Check what was followed before you rely on it.

### Buttons

- **Run All-in-One Scan** (Ctrl+Enter): creates a case and runs every module that matches your seeds.
- **Stop All**: cancels everything that is running.
- **Cancel Auto-Pivot**: keeps the current round but follows no more leads.
- **Analyze & Build Dossier**: rebuilds the report from the results so far.
- **AI Investigate**: your AI provider reviews results and runs follow-up searches.
- **Clear**: empties the form for a new person.

## Scan Runs

![Scan running](docs/img/scan-running.png)

- The banner at the top says which round you are in and what is running. It stays until the whole job, including every pivot, is finished.
- Each module shows its state (idle, queued, running, done or error) with how much it checked and found.
- Each module has a checkbox to leave it out, plus its own **Run** and **Stop**. **Show Standby Modules** lists those your seeds do not use, and **Enable All** ticks everything.
- **Live Telemetry Stream** is the running log. **Clear Log** empties it.
- If you try to start a pivot or build the report too early, you will be prompted to wait, or to stop and start over.

**Scan times** depend on what you enter. An email alone finishes its first round in seconds. A username scan takes minutes, and its progress bar can sit at full while it goes back over sites that did not connect (the log says **Rechecking**). The deep scan with auto-pivot used for the screen snips shown here ran 4 rounds in about 7 minutes and produced 72 findings.

When everything is finished a **Scan complete** window gives the totals.

![Scan complete](docs/img/scan-complete.png)

## Modules

| Module | Requirement | Definition |
| :-- | :-- | :-- |
| Username Scanner | username | Checks whether the handle exists on thousands of sites, including adult and dating sites so you can find accounts you forgot about. |
| Fediverse & Matrix Handles | username | Mastodon, Misskey, Lemmy and Matrix servers. |
| Full-Name Search | full name | GitHub, GitLab, Stack Exchange and the Internet Archive. |
| People-Search Broker Sweep | full name | Looks for a listing on known people-search sites and feeds the removal tracker. |
| Email Account Scanner | email | Passive checks of where an address is registered. It sends no login or reset messages. |
| Rich Verified Profiles | username or email | Public profile data from Keybase, GitHub, GitLab, Bluesky, Reddit, Gravatar and others. |
| Breach, Infostealer & Code Exposure | email or username | Public breach and malware-leak indexes and code commits. Passwords are never shown. |
| OpenPGP Keyservers | email | Public encryption keys, with any names and other addresses on them. |
| Domain, DNS & Personal Site | email or URL | Mail and DNS records, domain registration, personal-site links and certificate history. |
| Phone & Telecom | phone | Carrier, region, time zone, internet-phone detection and ready-made searches. |
| Web Archive & Wayback | URL | Old captures of a page. |
| Media & Social URL Metadata | URL | Title, author and dates from video, audio and social links. |
| File EXIF, GPS & Document Forensics | file | Hidden data in photos, video, PDF and Office files. |
| Passive Web People & Reverse-Phone Search | name, email, phone or username | Web searches, keeping results that match. This is where API keys matter most. |
| Public, Academic & Regulatory Records | full name | Campaign finance, health-provider, securities, radio licence, court, research and encyclopedia records. |

## Dossier

The report is called the dossier. Its tabs are **At a Glance, Overview & Risk, Accounts, Phone & Telecom, Breaches, Public & Web, Timeline, Entity Graph, Media & EXIF, Unverified, Photos, Removals** and **Pivots**. The pivot chain at the top shows every round that was followed.

### At a Glance

The report opens here. Each card covers one thing to worry about: password-stealing malware, leaked passwords, data breaches, sites selling your details, home address, phone number, birth date, relatives, ID and bank details, and your photos. Each says what was found and what to do about it.

| Card label | Meaning |
| :-- | :-- |
| Act now | Malware on record copied saved passwords tied to your email. |
| Needs attention | Something of yours was found. |
| Check this | A clue that may or may not be you. |
| Not checked | A source did not run or did not answer, so the app cannot say. |
| Check yourself | Something the app cannot search for you, such as copies of your photo. |
| Nothing found | The sources checked answered and had nothing. It is not proof that nothing exists. |

### Accuracy and Confidence

| Label | Definition |
| :-- | :-- |
| Confirmed | Strong evidence, such as name and place matching from an independent source. |
| Corroborated | More than one weaker signal agrees, such as a matching photo, first name or location. |
| Unverified | Only the name or handle matched. Treat it as a lead, not a fact. |

Two separate scores run from 0 to 100:

- **Dossier confidence** is how likely the profile describes the right person. It counts independent sources, not the number of hits, and stays below 80 without a hard identifier such as an email or phone.
- **Exposure risk** is how much sensitive material is public.

Results whose name or place conflicts with what you typed are held out of the profile, so a namesake does not get mixed into your report.

Findings can also carry a badge saying how they were checked: **API Verified** (the service answered directly), **Live 200** (the page loaded), **WAF 403** (bot protection refused), **Rate Limited**, or **SPA Shell** (the page cannot be verified without running it).

Filter with **All, Verified Only, Confirmed, Corroborated, Unverified**, or search the findings (press **/**).

### Overview and risk

The identified profile (names, addresses, relatives, ages, handles, emails, phones), the exposure risk score with suggested fixes, the executive brief and the confidence breakdown.

### Accounts

Accounts found for the person, grouped by type, each with its grade and how it was checked.

![Accounts](docs/img/dossier-accounts.png)

### Phone and telecom

Numbers linked to the person, with region, carrier and where each one came from. A number seen only in a directory snippet is not treated as verified.

### Breaches

Known data leaks and infostealer hits, with what kind of data was exposed. An infostealer hit means malware may have taken saved logins from a device: scan it, then change passwords from a clean one and sign out other sessions.

![Breaches](docs/img/dossier-breaches.png)

### Public and web

Public records and web pages that mention the person.

![Public records and web mentions](docs/img/dossier-public.png)

### Timeline

Account creation, breach, registration, archive and photo dates in order.

![Timeline](docs/img/dossier-timeline.png)

### Entity graph

Links accounts, emails, places and names. Zoom with **+**, **-** and **Fit**, drag to move, click a point to inspect it, and switch layers such as attribute hubs, unverified items and pivots.

![Entity graph](docs/img/dossier-graph.png)

### Media, EXIF and unverified

**Media & EXIF** shows what uploaded files reveal. **Unverified** holds possible namesakes, kept apart from the profile.

![Unverified results](docs/img/dossier-unverified.png)

## Photos

Pictures found on matching profiles, strongest first. Each has links to reverse-image search it on **Google Lens, Yandex, TinEye** and **Bing**. The **Your photos** card on At a Glance links to TinEye, Google Lens and Yandex, where you can drop in a picture from your own device. The search site receives a copy of it. If you have a paid TinEye API key, a scan with an uploaded photo searches TinEye for you. The app also compares picture fingerprints, which links accounts that reuse a photo. Tick some and press **Pivot on selected photos** to scan the pictures themselves and merge what they reveal into the case.

![Photos](docs/img/photos.png)

## Removing your information

![Removal Center](docs/img/removals.png)

The Removal Center walks you through four steps:

1. **Pick.** Sites and accounts where this person turned up, with several listings from one site shown as one row. Each says plainly whether it is an email request or something you do yourself on a web form.
2. **About you.** Your name, the email you want replies at, and where you live. Letters name a privacy law only if one covers you. A state with no general consumer privacy law, such as Ohio, gets a plain request under each company's own opt-out policy. Canada, the EU and the UK are listed too. Tick the box saying you are this person or their authorised agent; no letter is written until you do. Set up sending from the app here, once.
3. **Review.** Each email appears the way it will arrive, one at a time, with your details highlighted. Press **Looks good** on each one, or **Approve all** to do the whole batch in one tap. You can **edit** a letter, and **Reset to original** brings the first version back. A line tells you why a law is cited, and a letter that names a law which does not cover you cannot be sent.
4. **Send.** One summary ("6 emails will go out, 2 need you to use a web form") and one Send button. Sites that share one mailbox get a single email. Web-form and account items get a card with **Open link**, **Copy my details** and **Mark done**.

![Letter preview](docs/img/removal-preview.png)

### After you send

Open **Replies and follow-ups** at the top of the Removal Center and press **Check my mail**. FindMe reads your inbox with the same app password you used to send, only while the app is open (or during the weekly check, if you turn that on), and only for replies to its own letters. The screen says "Mail checked as of ..." so you know how fresh it is. It does not watch your mail while it is closed unless you turn on the weekly check.

- **Needs you.** A company asked you to confirm the request or use its form. The button opens the link only if it is a secure link on the company's own site.
- **Held for review.** A reply says your data was removed, but the sender could not be verified (no matching mail-server check and no reference to your letter). Nothing changes until you read it yourself.
- **Confirmed by broker** means a verified reply said so. **Not in latest search** means a later search of that site did not turn up the listing; it is not proof of removal, so open the old link to check.
- **Bounced.** If an address bounces, that company moves to its web form for you, and only you.
- **Due follow-ups.** A request is due 25 days after it was sent (45 days once a verified reply acknowledges it). A banner counts them and **Draft the follow-ups** prepares letters for you to review and confirm. Nothing is sent by itself. **Add reminder to my calendar** downloads a one-day event that works even when FindMe is closed.

### Weekly check (Windows)

Off by default. Tick **Check this case every week** in the Removal Center and, once a week, even when FindMe is closed, it searches the people-search sites again, checks your mail for broker replies and tells you what is due. It never sends anything.

### Sending from inside the app

Open **Send from the app**, choose your provider, enter your address and an **app password**, and press **Sign in and save**. An app password is a separate password you create for one program and can cancel at any time. You do this once.

- Gmail: turn on 2-Step Verification, then [create an app password](https://myaccount.google.com/apppasswords).
- Yahoo: [account security](https://login.yahoo.com/account/security).
- iCloud: [Apple account](https://account.apple.com), then Sign-In and Security.
- Other providers: enter the SMTP server and port. Outlook.com and Hotmail usually block this.

![Email setup](docs/img/removal-mail.png)

### You Make the Final Call

- Nothing is sent automatically. You preview and confirm each batch.
- Broker contact addresses come from the [Delistd](https://github.com/drumandbytes/delistd) dataset (MIT licence, built on the California data broker registry), retrieved December 2026. About 280 brokers have only a web form and are never emailed: use the **Open link** button on their Do it yourself card.
- **Send to every broker** (Pick step, advanced, closed by default) emails brokers that did not show you in the scan: up to 100 letters a batch and 400 emails a day. You still read and approve every letter.
- **California residents:** the state's [DROP](https://privacy.ca.gov/drop/) tool sends one request to every registered broker. FindMe shows a card with the link when you pick California.
- A company may answer by asking you to use its form or verify your identity. Check your inbox.
- Companies can refuse for public records, or where a law's size limits do not cover them. This is not legal advice.
- **AI removal plan** (needs an AI provider) reads each site's privacy pages and drafts steps and letters. Read them before sending.
- **Mark done** and the **Broker tracker** tab record progress.

![Broker tracker](docs/img/removal-tracker.png)

## Pivots

Suggested next searches, ranked by how much they are likely to add. Filter by **High, Medium, Phone** or **Visual & Dorks**. Select several and press **Run Selected Pivots**, or merge one into this case or start a new case from it. A "dork" is a ready-made search-engine query that opens in your browser.

- **Run it here:** a dork card can run its search for you, using your search keys or the free Yahoo search, and lists the results under the card. It only runs when you press it, it sends that one query, and the results are not added to the report.
- **Suggested leads** (a handle taken from another email address, a place named in a people-search listing) and the relatives search are clues that may belong to someone else. They never run on their own.
- **Show more leads:** the best leads show first; the button above the list reveals the rest. Hidden leads are never followed by auto-pivot.
- **New dorks** look for the handle in URLs and @mentions, "survived by" obituaries, voter and property records, patents and licences, and amateur-radio callsigns when a bio mentions ham radio.

![Pivots](docs/img/pivots.png)

## Cases and exports

**Cases** (or **Sessions**) lists saved searches. Filter them, reopen one, give it a label and notes, delete one, or **Wipe All**. Deleting also clears the search cache.
**Case label** names the case. **Hide Fields** collapses the individual fields.

![Cases](docs/img/cases.png)

From the dossier you can **Share Dossier** or export as **HTML, Markdown, JSON, CSV, STIX 2.1** (a threat-intelligence format) or **Print / PDF**. Exports contain personal data, so store and share them with care.

| Keys | Action |
| :-- | :-- |
| Ctrl+Enter | Run All-in-One Scan |
| / | Search findings |
| Esc | Close a window or drawer |
| ? | Show shortcuts |

## API keys

Every scan runs without a key. Here is exactly what keys change.

| Part of the scan | Without keys | With keys |
| :-- | :-- | :-- |
| Web people and reverse-phone search | Free search engines only, which often block or thin out results | Every service you added, plus the free engines |
| People-search broker sweep (the listings you would want removed) | Free search only, so listings are easily missed | Asks a search service about each broker, plus the free search |
| Court records | Not available from CourtListener | CourtListener results |
| Username, email, breach, profile, phone, domain, archive and file checks | Full | No change: these do not use keys |

For the broker sweep, a **Parallel** key matters most: in testing it was the only search service that returned people-search listings, so the app uses it for that sweep whenever you have added it.

Better web results also improve the rest of the report. A newly found profile or address can become the next [pivot](#pivots), and a second independent source can raise a finding's grade.

### Getting and adding keys

1. Open a link in the table below and create an account.
2. Copy the key from that service's dashboard.
3. In the app, open **AI Engine**, then **Search keys**, and paste it in.
4. Tick **Remember keys on this device** so you only do this once, then press **Save search keys**.

![Search keys](docs/img/settings-search-keys.png)

| Service | What it adds | Free allowance (checked December 2026) | Get a key |
| :-- | :-- | :-- | :-- |
| Parallel | Web search, and the best results for the broker sweep | Signup credit, plus $5 of credit a month | [platform.parallel.ai](https://platform.parallel.ai/) |
| Serper | Google results | 2,500 searches at signup | [serper.dev](https://serper.dev/signup) |
| Tavily | Web search | 1,000 credits a month, no card | [app.tavily.com](https://app.tavily.com/) |
| Brave | Independent web index | $5 of credit a month (about 1,000 searches) | [Brave Search API](https://api-dashboard.search.brave.com/register) |
| CourtListener | Court records, which need a token | Free account | [courtlistener.com](https://www.courtlistener.com/register/) |

TinEye also has a paid API for automatic reverse-image search. It is optional and not needed for the free photo links.

None of the services in the table needed a payment method to sign up as of December 2026. Prices, allowances and signup rules change, so check the provider's own page. A deep scan with auto-pivot can use well over a hundred searches across your engines.

Remembered keys are stored **unencrypted** on your device. **Forget saved keys** removes them, including saved email sign-in details.

## AI features

AI is optional. The built-in engine builds the whole dossier without it.

With a provider set up, the app can rewrite the executive brief, run **AI Investigate** (judge results and run follow-up searches, up to 5 rounds by default) and write removal plans.  It is your responsibility to verify what an agent produces if you choose to use one.

| Provider choice | Needs |
| :-- | :-- |
| Built-in engine | Nothing. The default. |
| Ollama | Ollama running on your own computer |
| OpenRouter, OpenAI or compatible, Anthropic, Google Gemini | Your API key |

![AI settings](docs/img/settings.png)

On Windows you can also sign in with an AI subscription you already pay for. When you ask for it, the app downloads a small open-source helper (CLIProxyAPI, about 29 MB) and checks it against a fixed checksum. Your logins stay in the app's data folder. Some providers restrict using a consumer plan this way, so read their terms.

Findings are sent to whichever provider you choose.

## Android

The Android app has the same engine and screens as the Windows one, with these differences:

- A **Scan running** notification shows while a job works, so you can use other apps, and **Scan complete** appears when it finishes.
- The AI subscription helper is not available.
- Exports use the Android share sheet.
- **Update now** downloads and installs a newer APK after you confirm it in the system installer.
- The weekly check is not available, and photos and phone numbers are not read from some web pages.

<img src="docs/img/android-dossier.png" alt="Exposure risk score on Android" width="260" /> <img src="docs/img/android-accounts.png" alt="Found accounts on Android" width="260" /> <img src="docs/img/android-removals.png" alt="Removal Center on Android" width="260" />

## Privacy and storage

- Scans send what you type to the sites being checked, breach indexes, public-record services and search engines. Those services have their own logs and terms.
- Cases, saved keys, saved email sign-in and a one-day search cache are stored on your device, **unencrypted**. Lock your device and delete cases you no longer need.
- Removal requests you send are logged in `removal_ledger.sqlite`: broker, case id, time, method and a short hash of the letter. It never holds letter text, names or email addresses; broker keys and letter hashes are salted, and **Wipe all** or deleting a case erases the rows.
- The Windows app listens only on your own computer by default.

## Troubleshooting

| Problem | What to try |
| :-- | :-- |
| A scan finishes in seconds | Normal for an email or phone alone. Add a username or full name, or leave auto-pivot on. |
| Many sites show as blocked or rate limited | Those are unknowns, not "no account". Wait a while and run the module again. |
| Few or no web results | Free search engines are probably blocking. Add a [search key](#api-keys). |
| Results about other people | Add a location or another identifier, use **Verified Only**, and treat lone hits on unfamiliar sites with suspicion. |
| Send button is greyed out | Preview the letters, tick the authorisation box, and set up email sending. |
| Email sign-in fails | Use an app password, not your normal password. |
| Old version still showing on Windows | Press Quit in the old window (or wait two minutes after closing its tab), then start the new one. Only if it is stuck, end `FindMe.exe` in Task Manager. |

## Glossary

| Term | Meaning |
| :-- | :-- |
| Seed | Something you type in to start a search. |
| Handle | The short account name someone uses on a site. Different people often use the same one. |
| Namesake | A different person who shares the name or handle you searched. |
| Persona cluster | A group of results that appear to belong to one person. |
| Anchor | A fact you supplied or that is strongly proven, which other results are compared against. |
| Data broker | A company that publishes personal details gathered from records. Also called a people-search site. |
| Infostealer | Malware that steals saved logins. |
| EXIF | Hidden data in a photo, such as camera model, time and sometimes location. |
| WAF | A site's bot protection. |
| Canary check | The scanner also asks for a made-up handle. If the site says that exists too, the hit is discarded. |
| Zero-key | Works without any account, API key or payment. |

## Responsible use

FindMe reads publicly accessible information. It does not send password-reset or one-time-code messages, bypass logins, read private accounts or show leaked passwords.

Use it to check your own exposure, to help others with their consent, or for authorised work, journalism and research. Do not use it to stalk, harass or locate someone who does not want to be found. Do not use results for decisions about employment, housing, credit or insurance: it is not a consumer reporting agency and results can be wrong. You are responsible for following the law and each site's terms.

## License

FindMe is free to download and use. The program and its code are all rights reserved: see [LICENSE](LICENSE). Versions published earlier under the MIT License stay under it. Bundled site and directory data keeps its own licenses, listed under Credits.

## Credits

Bundled data and licence texts are listed in the [third-party notices](osint_engine/data/THIRD_PARTY_NOTICES.md).

These projects informed the built-in code that replaced the external tools of earlier releases:

- **Usernames, email and accounts:** [Maigret](https://github.com/soxoj/maigret), [Sherlock](https://github.com/sherlock-project/sherlock), [WhatsMyName](https://github.com/WebBreacher/WhatsMyName), [Holehe](https://github.com/megadose/holehe), [Social-Analyzer](https://github.com/qeeqbox/social-analyzer), [User-Scanner](https://github.com/kaifcodec/user-scanner), [Socialscan](https://github.com/iojw/socialscan), [GHunt](https://github.com/mxrch/GHunt), [Instaloader](https://github.com/instaloader/instaloader)
- **Phone:** [PhoneInfoga](https://github.com/sundowndev/phoneinfoga), [Ignorant](https://github.com/megadose/ignorant), [Google libphonenumber](https://github.com/google/libphonenumber)
- **Archives, media and files:** [Waybackpy](https://github.com/akamhy/waybackpy), [yt-dlp](https://github.com/yt-dlp/yt-dlp), [ExifTool](https://exiftool.org/)
- **Account deletion links:** [JustDeleteMe](https://github.com/jdm-contrib/jdm)
