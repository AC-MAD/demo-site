# Audit: demo-site (Jisr demo), 17 Dec 2026

Read-only check of `main` (c69074f). **Nothing changed on main, Pages, CNAME or DNS.** Not legal advice.

## Status

- **What it is:** a single-file landing page for an **invented** product, "Jisr": German-learning decks for Arabic speakers. Prices €9 / €29 / €49, EGP toggle, FAQ, **fake checkout** (no payment, no storage, no sending).
- **Demo labelling:** a demo bar is visible ("DEMO"). Good.
- **Test (Puppeteer, local):** loads, HTTP 200, 0 JS errors. favicon.ico returns 404.
- **Last changed:** 16 Dec 2026.

## Domain / DNS (pending)

- `CNAME` contains **test.chouifi.com**, but the README still names **test.tayyib.dev** and describes the DNS record for tayyib.dev. That's inconsistent.
- I couldn't check whether the DNS record for `test.chouifi.com` (CNAME → ac-mad.github.io) exists and whether GitHub Pages shows the domain as verified: the Pages API isn't reachable from this session.
- **Hamza:** check the Pages status in the repo settings and the DNS at Namecheap. I made **no DNS changes**.
- After deciding, align the README with the CNAME (in a later step, on a branch).

## Legal gaps

1. **Impressum / Datenschutz / AGB:** the words appear on the page, but there are no working pages behind them. Even a demo on a public subdomain of a personal/business domain needs an Impressum (which could be the central one on chouifi.com) and a privacy-policy link.
2. **External requests:** fonts load from **cdn.jsdelivr.net** (@fontsource: Fraunces, Inter, Noto Naskh Arabic). That passes the IP address to jsDelivr. Host them yourself or use system fonts (Arabic needs a suitable system fallback).
3. **Prices on a public page:** even with the demo label, €9 / €29 / €49 plus a checkout button can read as a real offer. Keep the demo label visible on every price card and in the checkout.
4. No tracking, localStorage or fetch found. Good.

## Keep or kill?

- **Recommendation: freeze it (keep, but don't develop it further).**
- Jisr is a **language product**. For the current product phase, language products are excluded (Phase 2 rule), so it's not a focus.
- As a **design and technical demo** (pricing toggle, RTL/Arabic typography, checkout flow) it has some portfolio value.
- **Quick wins later (about 30 minutes, on a branch):**
  - legal links to the central Impressum and privacy policy
  - self-hosted fonts or system fonts
  - fix the README domain
- **Kill (take Pages offline)** if test.chouifi.com isn't wanted. That is Hamza's action in the GitHub settings.

## Decisions for Hamza

1. Should test.chouifi.com stay live? Is the DNS set up?
2. Freeze as a portfolio demo, or switch it off?
3. Point the legal links to the central chouifi.com Impressum and privacy policy (once they're filled in)?
