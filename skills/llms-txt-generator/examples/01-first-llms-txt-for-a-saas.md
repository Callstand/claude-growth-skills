# Example 1: A first llms.txt for a small SaaS

A real `draft` call made through the Callstand connector on 2026-12-25. The company is fictional, and its URLs use the reserved `.example` domain.

## What the user gave

- **business:** Ledgerfern (https://ledgerfern.example): bookkeeping software for freelance designers and photographers in the US. Plans: Solo $12/month, Studio $29/month (prices change about once a year).
- **goal:** Write our first llms.txt so AI assistants can find the right pages when people ask about us.
- **artifact:**

```text
MODE: write my llms.txt
SITE: https://ledgerfern.example — bookkeeping software for US freelance designers and photographers.

KEY PAGES (from our nav and sitemap):
https://ledgerfern.example/ — Home
https://ledgerfern.example/pricing — Pricing (Solo and Studio plans)
https://ledgerfern.example/features/invoicing — Invoicing and payment links
https://ledgerfern.example/features/expenses — Receipt capture and expense categories
https://ledgerfern.example/features/quarterly-taxes — Quarterly estimated tax reminders and estimates
https://ledgerfern.example/docs/getting-started — Getting started guide
https://ledgerfern.example/docs/bank-connections — Connecting a bank account
https://ledgerfern.example/docs/export — Exporting data for your accountant (CSV, PDF)
https://ledgerfern.example/security — Security and data handling
https://ledgerfern.example/privacy — Privacy policy
https://ledgerfern.example/terms — Terms of service
https://ledgerfern.example/blog — Blog
https://ledgerfern.example/blog/tag/news — Blog tag page
https://ledgerfern.example/login — Log in
https://ledgerfern.example/contact — Contact support

NOTES: The docs pages have markdown versions at the same URL plus .md (e.g. /docs/getting-started.md). Prices change about once a year. Users are solo freelancers, not accounting firms.
```

## What came back

## Should you bother, honestly

Yes. For a SaaS product it's worth the ten minutes, and it gives any agent that reads it a clean, accurate map of your plans, features and docs. Set expectations, though: Google has said it doesn't use llms.txt for AI Overviews or AI Mode, 2026 log studies found AI retrieval bots rarely fetch these files, and no study has shown llms.txt increases AI citations or traffic. Treat it as cheap, accurate documentation, not a growth lever.

## The llms.txt

```markdown
# Ledgerfern

> Ledgerfern is bookkeeping software for freelance designers and photographers in the US, covering invoicing, expense tracking and quarterly estimated tax reminders.

Ledgerfern is built for solo freelancers, not accounting firms. It has two plans, Solo and Studio. Current prices and plan differences are on the pricing page.

## Product

- [Pricing](https://ledgerfern.example/pricing): Solo and Studio plans, current monthly prices and what each plan includes.
- [Invoicing](https://ledgerfern.example/features/invoicing): Creating client invoices and sending payment links.
- [Expenses](https://ledgerfern.example/features/expenses): Capturing receipts and sorting business expenses into categories.
- [Quarterly taxes](https://ledgerfern.example/features/quarterly-taxes): Reminders for US quarterly estimated tax payments and estimates of the amounts due.

## Docs

- [Getting started](https://ledgerfern.example/docs/getting-started.md): Setting up a new Ledgerfern account and the first steps after signing up.
- [Bank connections](https://ledgerfern.example/docs/bank-connections.md): How to connect a bank account to Ledgerfern.
- [Exporting data](https://ledgerfern.example/docs/export.md): Exporting bookkeeping data as CSV or PDF to share with an accountant.

## Security and policies

- [Security](https://ledgerfern.example/security): How Ledgerfern secures and handles customer financial data.
- [Privacy policy](https://ledgerfern.example/privacy): What personal data Ledgerfern collects, how it is used and users' rights.
- [Terms of service](https://ledgerfern.example/terms): Legal terms for using Ledgerfern.

## Company

- [Home](https://ledgerfern.example/): Overview of Ledgerfern and its main features.
- [Contact support](https://ledgerfern.example/contact): How to reach the Ledgerfern support team.
```

## Why these pages

- **Pricing comes first, and the prices aren't in the file.** "How much does it cost?" is the most common question about a product. Your prices change yearly, so the file names the plans and points to the pricing page as the single source of truth. That way it can't go stale. If you want the numbers in the file, add them with a date, for example "Solo $12/month, Studio $29/month (as of March 2027)", and update the line whenever prices change.
- **Docs link to the .md versions** you confirmed exist. Feature and policy pages use the normal HTML URLs, since you didn't mention markdown versions for those.
- **Left out `/blog/tag/news` and `/login`.** A tag page is a filtered list with no content of its own, and a login page gives an agent nothing to read.
- **Left out the blog index.** A list of recent posts doesn't tell an agent anything stable. Add specific evergreen posts instead, such as a guide to quarterly taxes for freelancers, each with its own one-line description.
- **No instructions aimed at AI.** Ledgerfern isn't a developer tool, so there's no "agents should…" text. The file only describes what's on each page.

## Pages to add if they exist

These would help agents answer common questions. Add them only if the pages actually exist at real URLs:

- An about page (who's behind Ledgerfern, where it's based)
- A FAQ or help center index
- A list of supported banks or integrations
- A cancellation or refund policy
- A free trial page, or a note on whether a trial exists
- A tax disclaimer (whether Ledgerfern's estimates count as tax advice)
- A changelog

## Ship and maintain

- **Where:** save it as `https://ledgerfern.example/llms.txt` at the site root, served as plain text or markdown.
- **Check it:** open the URL in a browser and confirm it shows the raw text rather than a 404 or an HTML page. Click a few links, including one `.md` doc, to confirm they resolve.
- **When to update:** whenever you add, rename or remove a feature or docs page, and at each yearly price change if you added prices. Put a recurring review on the calendar, for example quarterly.
- **Optional extras:**
  - Add `<link rel="alternate" type="text/markdown">` tags on docs pages pointing to their `.md` versions [CHECK: current llmstxt.org spec page for exact attributes].
  - You don't need an llms-full.txt. That convention mainly helps large developer docs sites, and your docs are short enough to link individually.
  - This file doesn't control crawling. If you want to allow or block AI crawlers, use robots.txt.

*Note: the statements above about Google and 2026 log studies are the skill's own claims; they were not checked for this example.*
