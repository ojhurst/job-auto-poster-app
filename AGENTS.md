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

## Start here — you were probably handed this URL

If someone gave you a link to this repository and said "set this up," this
section is the onboarding. Work through it in order and tell them what you find
at each step rather than pressing on.

**Step 1 — Add the upload page to their website.** This is the only part that
touches their existing site, and it is self-contained enough to do first. It
gives them something visible early.

The page is an Astro page that lives in *their* repository, wrapped in *their*
layout, painted from *their* theme tokens. It is not styled by this product. Done
properly it looks like it was always part of the site, and it stays correct when
they redesign.

Ask them for the upload page template and its install prompt — they come with the
licensed download. The install prompt is written for you, not for them, and it
covers reading the site's theme, mapping the token names, and verifying the
result. Its central rule: **never write a hex colour into the page.** If you find
yourself typing `bg-[#1a2b3c]`, the page has stopped following their brand and
started carrying a copy of it.

Two preconditions worth checking before you promise anything. The site needs a
layout component, and it needs theme tokens — a `@theme` block for Tailwind v4,
or `theme.extend.colors` in a Tailwind config. If either is missing, say so
plainly. A page that guesses at someone's brand is worse than one that is
obviously unstyled.

**Step 2 — Stand up the receiver.** It needs a small always-on Linux box with a
public hostname and TLS. Not a laptop, and not a serverless function: the receiver
accepts phone uploads at any hour, holds files on disk while a job is processed,
and serves those images to Facebook and Google when a post is published. A
$5–$10/month VPS is comfortably enough.

Anything with a public IP works. See the README for a recommended host.

What the box needs: Python 3, `ffmpeg` for pulling frames out of uploaded video,
a reverse proxy terminating TLS, and a DNS record pointing at it. The upload
endpoint must be HTTPS — phones will not reliably post to plain HTTP, and the
files are photos of a customer's home.

**Step 3 — Email.** Two messages go out, and both are operational rather than
marketing. Get this working before connecting any platform, because the second
message *is* the approval mechanism.

*The review email* arrives after a job is processed. It carries a preview of every
drafted post and an approve button per platform. **Nothing publishes until someone
clicks one.** If this mail does not arrive, the pipeline has silently stopped, and
it looks exactly like having no work waiting.

*The confirmation email* arrives after a platform publishes, linking to the post
that just went live so the owner can look at the real thing.

Use **Resend**. Set `email.provider` to `resend`, put the API key in the secret
store, and name its path in `email.resend_api_key_param`. Gmail is supported but
costs a Google Cloud project, an OAuth client, and a consent flow before a single
message sends.

**Do not take your own word for it.** The pipeline ships a verifier, and it is a
two-step handshake on purpose:

```
python3 verify-email.py send
python3 verify-email.py confirm <code>
```

`send` checks the configuration, then mails a short code. `confirm` takes that
code back from a human who read it in their inbox.

**A 200 from the provider is not proof of delivery.** It means the API accepted
the message. An unverified sending domain, a spam filing, or a typo'd recipient
all return 200 and then never arrive. Only a human reading the code back proves an
email reached a person.

**Do not connect any platform until `confirm` passes.** Not as process hygiene —
because a pipeline whose review email silently fails does not look broken. It
looks like a pipeline with no jobs waiting, and it will look that way for weeks.

Failures to expect, all of which read like something they are not:

- **`403` with `error code: 1010`** — a proxy in front of the API blocked the
  request. It reads exactly like a bad key and is not one.
- **An unverified sending domain** — verify it in Resend before testing.
- **The message lands in spam** — still a broken review email. `confirm` failing
  because nobody could find the mail is the correct outcome, not a false alarm.

**Step 4 — Connect the platforms.** *Coming soon.* Facebook Page, Google Business
Profile, and the website publishing target.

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
