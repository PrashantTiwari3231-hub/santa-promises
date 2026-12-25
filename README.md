# Santa Promises — Promise of Tomorrow

**Live:** https://future-santa.pages.dev

A **Promise & Memory Platform**: create a promise or memory card today, seal
it, and reveal it on a future date — a birthday, an anniversary, Christmas,
or any day that matters. Recipients open their link with no login and no
payment, ever.

> This repository is a public showcase. The application code is kept in a
> private repository; this page documents the product, features, and stack.

## What it does

- **Create** — write a promise/message, pick from 14 templates (including
  premium designs, currently free during the Christmas launch), add reveal
  animations and stickers
- **Preserve** — promises are stored as time capsules with a chosen reveal
  date; collections group related promises together
- **Reveal** — on the day, the recipient opens the link and the envelope/
  card opens with animation. A Promise Journey tracks the promise over time
  and is never auto-marked fulfilled — only the people involved decide that
- **Sender-only accounts** — login is only for senders who want to manage
  their promises; viewers and recipients never need an account

## Tech stack

- **Frontend:** React + TypeScript
- **Backend:** Supabase (Postgres, Auth, Edge Functions)
- **Hosting:** Cloudflare Pages, auto-deploying from GitHub
- **Payments (planned):** Razorpay one-time checkout — no auto-renewal;
  currently in free-launch mode with all premium templates unlocked

## Status

Launched free for Christmas 2026. Actively maintained: security audits,
live smoke tests, and product iteration are part of the workflow.

## Author

Prashant Tiwari — cybersecurity & digital forensics student, UPSIFS Lucknow.
Building Santa Promises as a solo founder project.
