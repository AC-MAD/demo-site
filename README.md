# demo-site

A static demo landing page for an invented digital product ("Jisr": German-learning Anki decks, audio and grammar cheat sheets for Arabic speakers).

**This is a demo.** The checkout is fake: it charges nothing, stores nothing and sends nothing.

## Contents
- `index.html`: a single self-contained page (hero, features, how it works, pricing with an EUR/EGP toggle, FAQ, fake checkout modal). No build step.
- `CNAME`: the custom domain for GitHub Pages (`test.tayyib.dev`).

## Hosting
GitHub Pages, deployed from `main` / root.

## Custom domain DNS
At the DNS provider for `tayyib.dev`, add:

| Type | Name | Value |
|---|---|---|
| CNAME | `test` | `ac-mad.github.io` |

Then enable "Enforce HTTPS" in Settings → Pages once the certificate has been issued.

## Possible next steps (not set up)
- Payments: Paddle or Stripe hosted checkout (sandbox first)
- Fulfilment: Supabase (orders table, private storage, webhook Edge Function) + transactional email
- Analytics: cookieless (Plausible / Cloudflare Web Analytics)
- Legal pages (Impressum, Datenschutz, AGB, Widerruf) before any real sales
