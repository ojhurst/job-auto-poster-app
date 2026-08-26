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

## Install

*Coming soon.*

---

## Setup

*Coming soon.* This will cover connecting a Facebook Page, a Google Business
Profile, and your website.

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
