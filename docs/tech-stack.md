# Tech stack

| Area | Choice | Notes |
|---|---|---|
| Language (engine, server, site builders) | Python 3.12+ | Dependencies are deliberately few: the Gemini SDK, `python-dotenv`, `cryptography` |
| Language (app) | TypeScript, built with Vite | Search, DIG on demand and My DIGs |
| Page behavior | Plain JavaScript | No framework. Pages work without it for reading |
| Web server | Python's built-in HTTP server | Prototype-grade by design. See [Architecture](architecture.md) |
| Research and shaping | Google Gemini | Replaceable. A second engine on another model and search was built to prove it |
| Embeddings | `gemini-embedding-001`, 768 numbers per text, cut to 384 for the browser | One model for stories, iDIGs and Tune statements. See [Methodology](methodology.md) |
| Search | Serper | Also replaceable |
| Database | Supabase (Postgres) | Observers' saved items, invite codes and usage records. Anonymous: no names, no emails |
| Encryption | AES-GCM, key held in the hosting settings | Encryption at rest. Not end-to-end, and documented as such |
| Hosting | Railway | Auto-deploys on every push to `main` |
| Scheduled work | GitHub Actions | The daily feed run |
| Email | Resend (sending), a normal mailbox for the public addresses | Used for invites and contact, never for observers' identities |
| Blog | Separate site on Vercel | [theresonantbuilders.i-dig.io](https://theresonantbuilders.i-dig.io/) |
| Search engines and agents | Static pages, sitemaps, structured data | The map of meaning is published openly, and AI crawlers are allowed |

## Numbers (measured, December 2026)

| | |
|---|---|
| Subjects | 14 |
| Feeds | 42 |
| Cost of a DIG | about a cent or two |
| Cost of the daily run | a fraction of a cent for twelve feeds when measured in November 2026; one feed adds a news search of about $0.012 a day |
| Fixed hosting cost | Railway Hobby plan, about $5 a month |
| Automated tests | more than 700 Python tests, plus browser tests in real Chrome |

## Privacy by construction

- No analytics scripts, no third-party cookies, no ad or tracking hosts.
- The server holds a one-way fingerprint of the key and encrypted items. It never holds a name or an email for an observer.
- Spend caps and a kill switch limit what a mistake or an abuse can cost.
