# Architecture

## The shape

```mermaid
flowchart LR
  subgraph Sources
    RSS[RSS feeds: 42 feeds, 14 subjects]
    WEB[Search: Serper]
  end
  subgraph Daily["Every morning (GitHub Actions)"]
    SCORE[Score, de-duplicate, keep the best]
    BUILD[Write static pages and data files]
  end
  subgraph Engine["DIG engine (Python)"]
    R[1. Research with search grounding]
    S[2. Shape into dimensions, trails, questions]
  end
  subgraph Site["i-dig.io (Railway)"]
    PAGES[Static pages: readable by people, search engines and agents]
    API[API: sync, access, invites, owner tools]
  end
  DB[(Supabase: observers' saves, encrypted)]
  OBS([Observer's browser: Tune, display copy])

  RSS --> SCORE --> BUILD --> PAGES
  WEB --> R --> S --> PAGES
  PAGES --> OBS
  OBS <-- "Observer Key" --> API <--> DB
```

## What each part does

**The daily run.** Each morning a GitHub Action reads the feeds, scores each story (named author, a real summary, a sensible headline, freshness), drops near-duplicates and writes the result as static pages and data files. Stories are not dug automatically. Nothing costs more until a person asks, which keeps the daily cost a fraction of a cent.

**The DIG engine.** A DIG is two model calls. The first researches the subject with search grounding. The second shapes the findings into a fixed structure: the dimensions of meaning, trails to follow, and questions that go deeper than the story. The query type (news, idea, person and so on) changes the shape. A DIG costs roughly a cent or two. The model and the search provider are replaceable; a second pipeline on a different search and model was built to show that the structure, not the model, is the product.

**Subject, not article.** A DIG is about the subject, never a rewrite of an article. Curators can add their own passes (a statistical, historical or other reading) as a second step, clearly marked as the curator's own.

**The site.** Pages are plain HTML written by Python. They need no JavaScript to read, so search engines and AI agents see the same thing a person does. JavaScript adds Tune, saving and sync.

**Pillars, trails and vectors.** A DIG is explored through four pillars (Semantic, Experiential, Social and Wonder), and each pillar opens trails. Candidate trails are embedded, near-repeats are dropped, and the ones shown are chosen for variety across the pillars. Stories, curated iDIGs and Tune statements are embedded into one vector space with a single model, in advance, and Tune re-ranks the stream by cosine similarity to the statements the observer ticked, entirely in the browser. The full method is in [Methodology](methodology.md).

**Saving.** The server holds what an observer saves, encrypted with AES-GCM using a key held only in the hosting settings. The browser keeps a copy for display and for reading what is already open when the connection drops. Every save, note and delete goes through one function that undoes the edit if the server does not confirm it, so what you see and what is stored cannot drift apart.

**The Observer Key.** A key is free and has no email or name behind it. The server stores only a one-way fingerprint. An optional recovery question lets an observer get a new key for the same saves, and without one there is no way back. This is stated plainly on the access page.

## Deliberately prototype-grade

The product is real and tested. The hosting around it is built for one person to run cheaply, and a new owner would replace it.

| Today | Why it is fine now | What a new owner would likely do |
|---|---|---|
| Python's built-in web server, one process | Simple, readable, cheap | A production web framework behind their own load balancer |
| In-memory rate limits | No extra service to run | Shared rate limiting |
| Daily feeds in GitHub Actions | Free, visible, reproducible | Their own scheduler |
| Static pages rebuilt by Python and committed | Readable by search engines and agents with no runtime | Put them on their own CDN. This is a hosting change, not a code change |

Neither Python nor TypeScript is what limits scale. A DIG waits on the model and search providers for tens of seconds, so the limits are those providers, their cost, and the hosting above.

## Quality and safety nets

- More than 700 automated Python tests, and browser tests that drive real Chrome against a real server.
- A decision log that records why each choice was made.
- Spend caps and a kill switch on anything that costs money, and invite-gated access to it.
- A written pre-launch checklist, worked through item by item.
