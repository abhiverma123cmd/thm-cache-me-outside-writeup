# Cache Me Outside — TryHackMe Writeup

| | |
|---|---|
| **Platform** | TryHackMe |
| **Room** | [Cache Me Outside](https://tryhackme.com/room/cachemeoutside) |
| **Category** | OSINT |
| **Difficulty** | Medium (originally Easy) |
| **Type** | Passive + Active OSINT |

## Room Description

> Years after walking away from the scene, a retired hacker has left pieces of his identity scattered across the open internet.
>
> At first glance, it looks like nothing more than a leaked conversation screenshot. But buried in that image is the first thread of a much larger trail. Public profiles, forgotten details, and small mistakes begin to connect into something more deliberate.
>
> Someone wanted this person found.

We play the role of an OSINT investigator. Starting from a leaked conversation screenshot, we pivot across public profiles, Git metadata, social media, and geolocation until we build a complete identity profile of the target.

## Questions

1. What is the retired hacker's full name?
2. What email address did he accidentally expose?
3. What is his phone number?
4. In which city is he located?
5. Submit the name of the tram station where he got off on the 7th of May, 2026.

---

## Step 1 — Analyzing the Conversation Screenshot

The challenge provides a Discord-style chat screenshot. One user (`JJ ^_^`) mentions he quit hacking, took up hiking/cycling/running, and shares his fitness tracking profile:

```
https://www.komoot.com/user/5667624959835
```

Komoot is a public route/activity tracking platform — our first pivot point.

## Step 2 — Q1: Full Name (Komoot)

Opening the Komoot profile reveals:

- **Name: Jim Lee**
- Bio: ex-hacker trying to turn his life around through outdoor activities
- An external link to his GitHub: `github.com/jiml33t`

**Answer:** `Jim Lee`

> **Technique:** Profile pivoting — one public profile links to the next.

## Step 3 — Q2: Email Address (GitHub Commit Metadata)

The GitHub profile (`https://github.com/jiml33t`) looks empty — just one repository `jiml33t/jiml33t` containing only a `README.md`. No email anywhere on the page.

However, **Git stores author metadata inside every commit**, even when it isn't displayed on the profile. Two ways to extract it:

### Method 1: `.patch` view

Append `.patch` to any commit URL to see raw patch data including the author header:

```
https://github.com/jiml33t/jiml33t/commit/7b2c8e0a540c36f2e09da5945066020621d6a059.patch
```

Output:

```
From: jimleepro1-cell <jimleepro1@gmail.com>
Date: Thu, 16 Apr 2026 03:27:19 -0400
Subject: [PATCH] Initial commit
```

### Method 2: GitHub API

```bash
curl -s https://api.github.com/repos/jiml33t/jiml33t/commits | jq '.[].commit.author'
```

The commit was authored under an older account `jimleepro1-cell`, exposing the real email.

**Answer:** `jimleepro1@gmail.com`

> **Lesson:** Always use GitHub's no-reply email or configure `git config user.email` carefully — old commits permanently leak whatever address was configured at the time.

## Step 4 — Q3: Phone Number (Active OSINT — Email Auto-Reply)

No passive source reveals the phone number. This step requires **active OSINT**: send an email to the discovered address.

The target has an out-of-office autoresponder configured, which replies:

```
Good day,

I will be absent from the office while I prepare for a marathon.
You can contact me on my phone for anything urgent.

Best Regards,

JL
0x4A4C

JIM LEE
CYBERSECURITY CONSULTANT
jimleepro1@gmail.com

L33T SECURITY
PENTESTING · RED TEAM · CONSULTING
+40 743 321 239
```

Note the easter egg: `0x4A4C` is hex for "JL" (Jim Lee's initials). The `+40` country code confirms Romania.

**Answer:** `+40 743 321 239`

> **Lesson:** Auto-replies are an OSINT goldmine — signatures leak phones, employers, and role titles.

## Step 5 — Q4: City (Username Reuse + Image Geolocation)

Searching the reused username `jiml33t` surfaces his Instagram account (`instagram.com/jiml33t`), whose bio links to Threads: `threads.com/@jiml33t`.

A recent Threads post (dated May 7, 2026) reads:

> *"Just finished my last run before the big day, hopping on the tram for my well-deserved coffee at my favourite French supermarket."*

The attached roadside photo contains no EXIF data, but zooming into the leftmost building reveals signage reading:

```
IRIGATII.RO
```

`.ro` = Romania. A quick search shows irigatii.ro is located on Calea Buziașului / Calea Stan Vidrighin in **Timișoara** — confirmed via Google Lens / Google Maps.

Supporting signals:
- Romanian language context
- Eastern European infrastructure
- `+40` phone country code from Step 4

**Answer:** `Timișoara`

## Step 6 — Q5: Tram Station (Correlation OSINT)

Combining clues from the post:

- He took the **tram** near the irigatii.ro location (which sits at the terminus of tram line 4)
- His destination was a **French supermarket** → **Auchan** (French retail chain), located nearby on Calea Buziașului
- The "big day" = the marathon mentioned in the email auto-reply

Searching Google Maps for the tram stop serving that area (note: Google labels it under "train stations") identifies the stop where he got off.

**Answer:** `Piața Gheorghe Domășneanu`

---

## Final Answers

| # | Question | Answer |
|---|----------|--------|
| 1 | Retired hacker's full name | `Jim Lee` |
| 2 | Accidentally exposed email | `jimleepro1@gmail.com` |
| 3 | Phone number | `+40 743 321 239` |
| 4 | City | `Timișoara` |
| 5 | Tram station | `Piața Gheorghe Domășneanu` |

## Investigation Path

```
Screenshot → Komoot profile → Name + GitHub link
           → GitHub commit .patch → Exposed email
           → Email to target → Auto-reply → Phone number
           → Username reuse (jiml33t) → Instagram → Threads post
           → Photo analysis (IRIGATII.RO sign) → Geolocation → Timișoara
           → Post context (tram + French supermarket/Auchan) → Tram station
```

## Key Takeaways

- **Git metadata is forever.** Commit patches (`.patch` URLs) publicly expose author names and emails long after profiles are cleaned up.
- **Usernames link identities.** Reusing `jiml33t` across GitHub, Instagram, and Threads made cross-platform attribution trivial.
- **Auto-replies leak contact info.** A single email to the exposed address returned a full professional signature.
- **Images geolocate precisely.** One billboard ("IRIGATII.RO") identified the city, street, and transit stop — no EXIF required.
- **Small mistakes compound.** Each leak seems minor alone; chained together they reconstruct a complete identity, location, and daily routine.

*Room completed. Happy hunting!*
