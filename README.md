# Job Auto-Poster

Turn job-site photos into marketing content, automatically.

A tradesperson finishes a job, takes a few photos on their phone, and uploads them
with a spoken description. Job Auto-Poster reads the photos, writes the copy, and —
once a human approves — publishes to a Facebook Page, a Google Business Profile,
and the business's own website.

Every finished job is a marketing opportunity that goes to waste, because the
person who did the work has no time to write posts, rename photos, or update a
website. This closes that gap.

> **This repository is documentation, issues, and releases. It does not contain
> the application source.**

---

## Status

**Early. This repo is a stub.** The product works and is running in production for
its first business, but the packaged version described here is still being put
together. Sections marked *Coming soon* are deliberately blank rather than
speculative — they will be filled in as the release takes shape.

---

## How it works

```
Phone upload  ──►  receiver
                       │
                       ▼
      photos analysed, copy drafted per platform
                       │
                       ▼
             review email with previews
                       │
                 you approve
                       │
       ┌───────────────┼───────────────┐
       ▼               ▼               ▼
   Facebook          Google          Website
```

**It sees.** Every photo is described and scored — before/during/after, quality,
and what work is actually visible. Video gets frames pulled so those are read too.
Files are renamed to search-friendly names based on what is in the frame.

**It decides and writes.** It reads your live website to work out where a job
belongs — a section on an existing service page, or a new one — then drafts copy
for each platform in the owner's voice.

**You approve.** A review email shows a mockup of each post as the destination
will actually render it, plus exactly what will change on your site. Nothing
publishes until you click. Each approval link works once.

---

## What you need

Three things. Your AI assistant handles the wiring.

**1. A small server.** Job Auto-Poster runs on an always-on Linux box — not a
laptop, and not a serverless function. It accepts uploads from a phone at any
hour, holds the photos while a job is processed, and serves those images to
Facebook and Google at the moment a post publishes. A $5–$10/month VPS is
comfortably enough.

Any provider with a public IP works.

<!-- TODO(James): drop the hosting affiliate link in above.
     Checked 2026-08-26: affiliates.ts holds 34 entries and none is a VPS host
     (cloudflare and vercel are there, but neither runs this). No Hostinger
     enrolment found in mail either, so there is no existing link to reuse.
     The reference install runs on Hostinger -- their programme pays from 40%
     and you sign up at https://www.hostinger.com/affiliates. Once enrolled,
     add a hostinger entry to affiliates.ts so this stays the single source of
     truth, then reference it here. -->

**2. A Resend account** for email — see below for why it matters. Setup is one API
key. Gmail also works, but costs a Google Cloud project and an OAuth consent flow
before a single message sends.

**3. Your website's repository**, if you want jobs published to your own site.
Facebook and Google work without it.

---

## How the email works

Worth understanding, because **the email is the control surface**, not a
notification.

```
job processed
     │
     ▼
REVIEW EMAIL ──►  a preview of every drafted post,
                  one approve button per platform
     │
 you click one
     │
     ▼
  publishes  ──►  CONFIRMATION EMAIL, linking to
                  the post that just went live
```

**Nothing publishes until you click.** The review email shows each post rendered
the way its destination will render it — the Facebook post as a Facebook post, the
Google post with its button, and exactly which page on your site changes and how.
You approve the real artifact, not a description of it.

Each approval link works once, so a forwarded email cannot republish anything.

Afterwards a second email links straight to the live post, so you can look at the
real thing rather than trust that it worked.

Because approval happens *inside* the email, deliverability matters more here than
in most software. If the review email does not arrive, the pipeline has silently
stopped — and that looks identical to having no jobs waiting. Setup verifies email
before connecting any platform for exactly that reason.

---

## Setup

*Coming soon.* Connecting a Facebook Page, a Google Business Profile, and your
website.

---

## Setting it up? Hand this URL to your AI

The intended way to install Job Auto-Poster is to give this repository's URL to
whatever AI assistant you already work with, and say "set this up."

[AGENTS.md](AGENTS.md) is written for that assistant rather than for you. It opens
with an onboarding sequence, so pointing an agent at it starts the install rather
than dropping it into reference material.

The first step is adding the upload page to your website. It becomes an ordinary
page in your own repository, wrapped in your own layout, and painted from your own
theme colors — so it looks like part of the site rather than something bolted on,
and it still looks right after you redesign.

Your agent is told to stop and tell you if something is missing, rather than
inventing a look that approximates your brand.

---

## Reporting a bug or requesting a feature

**File it here:** https://github.com/ojhurst/job-auto-poster-app/issues

Use [Bug report](../../issues/new?template=bug_report.yml) or
[Feature request](../../issues/new?template=feature_request.yml).

**Scrub before you post.** This tracker is public. Logs and config carry domain
names, page IDs, file paths, email addresses, and the names of credential
locations. Replace them with placeholders. Never paste an access token, an
approval link, or the contents of a config file.

---

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## License

See [LICENSE](LICENSE). The source is not distributed under it.
