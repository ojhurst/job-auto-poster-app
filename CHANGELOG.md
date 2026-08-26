# Changelog

Build numbers are a single incrementing integer, reported at startup.

## Build 6

- Setup now proves email works instead of assuming it. `verify-email.py send`
  mails a code; `verify-email.py confirm <code>` takes it back from a human who
  read it in their inbox. A 200 from the provider is not delivery.
- No platform gets connected until that passes. A pipeline whose review email
  silently fails does not look broken -- it looks like a pipeline with no jobs.

## Build 3

- Documented what a customer actually needs: a small always-on server, a Resend
  account, and optionally their website's repository.
- Documented the email architecture, because the email *is* the control surface.
  The review email carries the approve buttons and nothing publishes without one;
  a confirmation email follows with a link to the live post. Setup now verifies
  email before connecting any platform -- an approval flow whose mail does not
  land is worse than none, because the failure is invisible.

## Build 2

- This URL is now the install entry point. Hand it to your AI assistant and say
  "set this up" -- AGENTS.md opens with an onboarding sequence rather than
  reference material.
- Documented the first step: adding the upload page to your site. It becomes an
  ordinary page in your own repository, wrapped in your layout and painted from
  your theme colours, so it survives a redesign instead of drifting out of date.

## Build 1

Repository stubbed out. Documentation, issue templates, and release home for Job
Auto-Poster.

No release published yet. The pipeline runs in production for its first business;
the packaged version is still being assembled. Install and setup instructions are
deliberately blank rather than speculative.
