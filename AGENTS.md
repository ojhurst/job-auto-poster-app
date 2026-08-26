# Job Auto-Poster — agent operating notes

You are an AI agent (Claude Code or similar) working for someone who runs **Job
Auto-Poster**. This file is intended to be everything you need to install,
configure, and drive it. You do **not** have, and do not need, the application
source.

> **Stub.** The product is real and running, but this document is not finished.
> Sections marked *Coming soon* are deliberately empty rather than guessed at.
> If you are reading this expecting complete operating instructions, they are not
> here yet — say so to the human rather than improvising.

---

## What it is

A pipeline that turns job-site photos into published marketing content. A
tradesperson uploads photos and a spoken description from a phone. The pipeline
analyses the photos, drafts copy for each platform, and emails the owner a review
with a preview of every post. On approval it publishes to a Facebook Page, a
Google Business Profile, and the business's own website.

## The shape worth understanding

Two ideas explain most of the design:

**It recommends, it does not silently publish.** The value is a human glancing at
a preview and clicking once. Do not look for a way to make it post unattended —
that is not an oversight, it is the point. A pipeline that posts mediocre content
to a real business's page is worse than nothing.

**Configuration is business-specific, source is not.** Owner name, phone, trade,
voice, website, and the locations of credentials all live in one config file.
Nothing about a particular business is compiled in. Two businesses run the same
build with different configs.

---

## Install

*Coming soon.*

## Configuration

*Coming soon.* This will document every config key and which are required.

## Running it

*Coming soon.*

## Checking on a job

*Coming soon.* Each job accumulates state in a manifest as it moves through the
pipeline — that manifest is the source of truth for what happened to a job and is
the first thing to read when something looks wrong.

## When something fails

*Coming soon.*

---

## Rules that will not change

These hold regardless of what the sections above eventually say:

- **Never publish without the human approving.** Do not click approval links on
  their behalf, and do not construct one. Approval links are single-use and grant
  publish rights to a real business's public presence.
- **Never paste credentials, tokens, or approval links into a chat, a log, a
  commit, or a GitHub issue.** Config stores the *locations* of secrets, not their
  values. Keep it that way.
- **A failure is never silent.** If a publish fails, surface the platform and the
  error to the human. Do not retry blindly and do not report success you have not
  verified.

---

## Reporting problems

Issues go to https://github.com/ojhurst/job-auto-poster-app/issues

Scrub domain names, page IDs, file paths, and email addresses before filing. The
tracker is public.
