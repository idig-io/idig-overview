# iDIG

**Quality content that inspires quality engagement. Optimized for intention over attention.**

iDIG helps people explore what is behind a headline, a question or a link: what is established, what is disputed and by whom, what the story leaves out, and the questions that go deeper than the story itself. Every page cites its sources, every published page is approved by a person, and nothing is ranked by how long it keeps you looking.

**Live:** [i-dig.io](https://www.i-dig.io/) · [About](https://www.i-dig.io/about/) · [Curators](https://www.i-dig.io/curators/) · [Contact](https://www.i-dig.io/contact/)

![iDIG home: one stream of stories across fourteen subjects, with Tune and search](assets/home.png)

> **What this repository is.** A guided overview of iDIG: the mission, how it is built, the tools behind it, and how it is run. The working code is private. This page is meant to let you judge the build without having to read it.
>
> **Status (December 2026):** beta, with a pilot of free Observer Keys going out in batches. During the beta only the curator makes new DIGs.

## Why it exists

Most of the web is tuned for attention. Feeds are ranked by what holds you, and the machine learns from your behavior. iDIG is built the other way around. You say what you are interested in, the stream follows only that, and the product has no reason to keep you longer than you need.

That shows up as concrete rules that are built in and tested, not slogans:

- **Ranking follows stated intent only.** The subjects, keywords and Tune statements you chose. Never clicks, time on page, scroll depth or anything inferred about you.
- **No tracking.** No third-party trackers, no advertising identifiers, no behavioral profile.
- **A finite stream.** A stated number of stories, then a deliberate "Show more". No infinite scroll, no autoplay, no streaks, no badges, no push notifications.
- **Sponsors never touch the content.** A sponsor never influences which story is chosen, how it ranks or how it is worded. Placement is labelled, and reporting is anonymous counts only.
- **People approve what is published.** A public iDIG is chosen and approved by a person, labelled as AI-assisted, and cites its sources.
- **You log in, but you do not trade your identity for it.** Saving needs a free Observer Key. There is no email and no name.

The full list is in [Principles](docs/principles.md).

## What you can do

| | |
|---|---|
| **Read** | One stream across 14 subjects and 42 feeds, refreshed every morning. Reading needs no key and no account. |
| **Tune** | Plain-language statements grouped by pillar: how a subject works, what it is like, who it affects. Tick the ones you are drawn to and the stream re-ranks itself by meaning, using vectors, in your browser. Nothing about your choices is sent to the server. See [Methodology](docs/methodology.md). |
| **DIG** | A DIG is a structured, sourced look at one subject through the four pillars: what is established, what is contested, what is missing, and trails to follow. Curators publish them. |
| **Save** | Bookmark stories and DIGs, add notes, and keep them on any device with a free Observer Key. |

![A curated iDIG: sourced, labelled as AI-assisted, with the curator's own note](assets/curated-idig.png)

## The method: four pillars, trails and vectors

This is the core of why iDIG exists. A subject is explored through four pillars: **Semantic** (ideas, concepts, mechanisms), **Experiential** (lived experience and practice), **Social** (people, institutions, competing interests) and **Wonder** (questions that invite contemplation beyond what evidence can resolve). Each pillar opens **trails**, follow-up questions that go somewhere the story did not.

Vectors read the meaning in the words of the content. They find and rank trails so that a reader is offered complementary directions across the pillars, never just the most popular one. The same vectors let a reader tune their stream by the pillars, on their own device, with nothing sent to the server and nothing learned from their behavior.

Vectors rank and shortlist. They never decide what is true or what is published: a model check judges scope, and a person approves every published page. Read the full method in [Methodology](docs/methodology.md).

## How it is built, in short

| Layer | What it is |
|---|---|
| **Engine** | Python 3.12. The DIG pipeline makes two model calls: research with search grounding, then shaping into a fixed structure. The model and the search provider are replaceable, and a second engine was built to prove it. |
| **Site** | Python writes static HTML pages. Pages carry plain JavaScript for behavior. Search engines and AI agents can read every page without running code. |
| **App** | TypeScript, built with Vite: search, DIG on demand, My DIGs. |
| **Data** | Supabase (Postgres) holds observers' saved items, encrypted at rest with AES-GCM. Content (feeds, stories, DIGs) is files in the repository. |
| **Hosting** | Railway serves the site and redeploys on every push to `main`. A daily GitHub Action builds the feeds. |
| **Models** | Google Gemini for research and shaping, and for the embeddings behind Tune. Serper for search. |
| **Tests** | More than 700 automated Python tests and browser tests that drive real Chrome. |

More detail: [Architecture](docs/architecture.md) and [Tech stack](docs/tech-stack.md).

## Built to be handed over

iDIG is built to a clear, demonstrably working state so that it can be licensed or sold to an owner with the legal resources, operations and reach to scale it. It is not built to be run by one person forever. Because of that:

- The decision log records why each choice was made.
- Where the hosting is prototype-grade, that is said plainly, with what a new owner would replace.
- The rules above are written as **terms that travel with the sale**, so a new owner inherits them.

If you are interested in licensing or taking it over, start with [For partners](docs/for-partners.md).

## Videos

Short how-to videos are coming.

| Video | Status |
|---|---|
| What iDIG is, in two minutes | Coming |
| Reading and Tuning your stream | Coming |
| Getting an Observer Key and saving across devices | Coming |
| What a DIG is and how to read one | Coming |

## Essays

- [The Dimensions of Meaning](https://theresonantbuilders.i-dig.io/the-dimensions-of-meaning): the thinking behind the three dimensions, and the move from relevance to resonance.
- [The Resonant Builders](https://theresonantbuilders.i-dig.io/): the blog.

## About the builder

Built by J. Paul Duplantis. [Get in touch](https://www.i-dig.io/contact/).

## Rights

© iDIG. All rights reserved. The screenshots show the live public site. Headlines and snippets in them belong to the outlets named in each card.
