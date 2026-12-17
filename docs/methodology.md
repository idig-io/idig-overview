# Methodology: four pillars, trails and vectors

This is the core of why iDIG exists. A subject is explored through four pillars. Each pillar opens trails, which are follow-up questions that go somewhere the story did not. Vectors find and rank those trails by the meaning in the words of the content, so that what a reader is offered next is chosen for depth and variety, not for popularity or for how long it holds attention.

## 1. The four pillars

| Pillar | What it explores |
|---|---|
| **Semantic** | Ideas, concepts, mechanisms and connections across bodies of knowledge. |
| **Experiential** | Lived experience, practical applications and different ways of seeing the world. |
| **Social** | People, communities, institutions, relationships and competing interests. |
| **Wonder** | Questions that invite contemplation beyond what evidence can fully resolve. |

Wonder is the fourth pillar and it is live. It does not resolve into an answer, so it is held to a stricter test than the others: a Wonder trail has to be anchored in a fact of the story, reframe the subject, rest on a real concept, and not resolve, and it must be plain, not a yes/no and not a near-copy of another trail. If it passes, the DIG has four pillars. If it does not, the DIG has three, because Wonder appears when the subject calls for it and not as a requirement.

The thinking behind the pillars, and the move from relevance to resonance, is in the essay [The Dimensions of Meaning](https://theresonantbuilders.i-dig.io/the-dimensions-of-meaning).

## 2. Trails are built off the pillars

A trail is a follow-up question. Each DIG writes a candidate set of them, and each belongs to a pillar. A trail carries:

- **A move**, one of eight fixed kinds of question (tension, mechanism, precedent, frame, stakes, hidden, scale, unknowns). It drives diversity and is never shown to the reader.
- **An angle**, a short phrase in plain words that names what this particular trail is about, for example "How a database mismatch actually happens".
- **A pattern**, one of a closed list of 25 structural and causal patterns, such as Feedback Loop, Moral Hazard, Lock-In or Threshold Effect. A pattern names the mechanism and not the players, so two unrelated stories can share one.

Every new DIG writes one trail per pillar, and Wonder is added when it earns it.

## 3. Vectors read the meaning in the words

An embedding model turns a piece of text into a vector, a list of numbers, so that texts with similar meaning sit near each other. iDIG uses one embedding model for everything (`gemini-embedding-001`), because vectors only compare meaningfully to others from the same model.

Vectors are what make the method work on the semantics of the content and not on its keywords:

- **Choosing trails.** Every candidate trail is embedded. Trails that loop back to a question already on the path are dropped. Then the ones shown are picked by balancing relevance against difference from those already picked (a standard method called maximal marginal relevance), so the reader gets complementary directions, not four versions of the same question.
- **Never popularity.** How often a trail has been followed is shown for transparency and never raises its rank.
- **Patterns across stories.** The closed list of patterns is designed so that trails from different DIGs can be linked by a shared, nameable mechanism and then narrowed by vector similarity within that pattern. The tagging is built, and the linking across DIGs is designed and not yet built.
- **Placing stories, iDIGs and statements together.** Every story, every approved iDIG and every Tune statement is embedded into the same space, so they can be compared directly.

## 4. Tune: the pillars as controls

Each subject and feed has plain-language statements grouped by pillar, for example "How something actually works, step by step", "A personal story or first-hand account" or "Who gains, who loses, and who decides". An observer ticks the ones they are drawn to, and the stream is re-ranked by how close each story's vector is to those statements.

- **It happens in the browser.** The story vectors are already in the page. Nothing about which statements were chosen is sent to the server.
- **It uses stated intent only.** The ranking depends on what the observer ticked and on nothing else: not clicks, time on page or history. That is what makes it different from an engagement algorithm.
- **The vectors are small on purpose.** For the browser, the embedding is cut to its first 384 numbers, scaled to unit length and rounded to whole numbers.

## 5. Where vectors help and where people decide

Vectors measure nearness. They do not decide what is true, what is in scope or what is published:

- A feed can shortlist a story with no keyword match because it sits near the subject, but a model check must then say it is in scope, and if the check fails nothing is let in.
- A person approves every published iDIG.

## 6. Why this matters for the build

- **Privacy follows from the design.** Personalization is computed on the observer's device from the observer's own choices, so there is nothing to track.
- **Depth is built in.** Trails are chosen for variety across the pillars, not for what keeps people clicking.
- **The model is replaceable.** The method lives in the pillars, trails, patterns and checks. A different embedding or research model can be used, and the content re-embedded, which costs a fraction of a cent for a day's stories.
- **The map is an asset.** The pillars, their vocabulary, the statements, the patterns and the vectors together form a map of meaning that people and agents can use. How and whether that map is shared with partners is an open decision.
