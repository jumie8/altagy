# ALTAGY

Nigeria classifieds marketplace frontend.

## Deploy
This repository now has a root `index.html`. For Netlify, import this GitHub repository and set:
- Build command: leave blank
- Publish directory: `.`

For GitHub Pages, open Settings → Pages → Deploy from a branch → `main` → `/(root)`.

## Current implementation status
This is currently a single-file HTML prototype. It persists state in browser `localStorage`; that data is private to each browser/device and is not a shared marketplace database. The account picker is simulated and is not Google OAuth. Messaging is local and does not deliver messages to another user. Ad publishing currently saves locally, not to a public server.

## Backend required for production
Before advertising ALTAGY as a real marketplace, connect Supabase (or another backend) for:
- Auth (email/password and Google OAuth with provider setup)
- Profiles and seller verification
- Listings and listing image storage
- Conversations/messages with row-level security
- Saved ads, reports, moderation and admin roles
- Server-side validation and rate limits

Never put a Supabase service-role key or payment secret in browser HTML. Use only the public anon/publishable key with strict RLS; privileged actions belong on server/Edge Functions.
