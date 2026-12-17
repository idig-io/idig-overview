# Methodology: meaning as vectors

iDIG's method rests on a simple idea: if you can place stories, subjects and plain-language statements in the same space of meaning, then "what does this person want to see" becomes a question of distance, and it can be answered without profiling them.

## 1. Everything is placed in one space

An embedding model turns a piece of text into a vector, a list of numbers, so that texts that mean similar things land near each other. iDIG uses one embedding model for everything (`gemini-embedding-001`, 768 numbers per text), because vectors only compare meaningfully to others from the same model.

Three kinds of things get a vector:

- **Stories.** Every story in every feed is embedded when the daily run builds the pages.
- **iDIGs.** Each approved, curated iDIG is embedded once. Only new ones are sent, so approving one more costs a fraction of a cent.
- **Tune statements.** The plain-language statements that observers tick, such as "How something actually works, step by step", "A personal story or first-hand account" or "Who gains, who loses, and who decides".

Because all three live in the same space, a statement can be compared directly to a story.

## 2. Three dimensions of meaning

The statements are written in three groups, so that an observer can say what they want along each:

| Dimension | The question it answers |
|---|---|
| **Semantic** | How does it work? |
| **Experiential** | What is it like? |
| **Social** | Who does it affect? |

A fourth, exploratory dimension, **Wonder**, does not resolve into an answer. It leads toward awe. It is still being worked out.

The thinking behind the dimensions, and the move from relevance to resonance, is in the essay [The Dimensions of Meaning](https://theresonantbuilders.i-dig.io/the-dimensions-of-meaning).

## 3. Tune: ranking by resonance, in your browser

When an observer ticks statements on the home page, the stream is re-ranked by how close each story's vector is to the statements they chose (cosine similarity).

- **It happens in the browser.** The story vectors are already in the page. Nothing about which statements were chosen is sent to the server.
- **It uses stated intent only.** The ranking is a function of what the observer ticked, and of nothing else: not clicks, not time on page, not history. That is what makes it a different thing from an engagement algorithm.
- **The vectors are made small on purpose.** For the browser the embedding is cut to its first 384 numbers, scaled to unit length and rounded to whole numbers. That is enough to rank, and it keeps the pages and saved DIGs light.

## 4. Where vectors help, and where a person decides

Vectors measure nearness. They do not decide what is true, what is in scope or what gets published. So each use is paired with a judgment step:

- **Finding candidates.** For a feed, a story with no keyword match can be shortlisted because it is near the subject. Nearness only shortlists: a model check must say it is in scope, and if that check fails nothing is let in.
- **Connecting DIGs.** Connections between DIGs use named, explainable patterns from a closed vocabulary (for example "Feedback Loop" or "Lock-In"), not an unexplained similarity score. A connection should be something a reader can understand and challenge.
- **Publishing.** A person approves every published iDIG.

## 5. Why this matters for the build

- **Privacy follows from the design.** Personalization is computed on the observer's device from the observer's own choices, so there is nothing to track.
- **Quality is not left to a model's mood.** Vectors rank and shortlist. Method and people decide.
- **The model is replaceable.** The embedding model and the research model can be swapped. A new owner would re-embed the content, which costs a fraction of a cent for a day's stories.
- **The map is an asset.** The dimensions, their vocabulary, the statements and the vectors together are a map of meaning that people and agents can use. How and whether that map is shared with partners is an open decision.
