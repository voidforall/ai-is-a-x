# AI is a X

> *"If it walks like a duck and quacks like a duck — it's a duck."*

This repo applies **duck typing** to AI.

Instead of asking *"what is AI?"* from first principles, we ask: **what does AI behave like?** For each metaphor, we list the shared traits between AI and the thing it resembles. If enough traits align — then in a meaningful sense, AI *is* that thing.

Each metaphor is a lens. No single lens captures everything. But together, they reveal something true.

---

## How to read this

Each entry is a two-column table:

| The Metaphor | AI |
|---|---|
| A trait of the thing | The equivalent trait in AI |

The goal is not to be exhaustive — it's to be **precise**. Every row should make you pause and think: *yes, that's exactly right.*

---

## AI is a Mirror

> *"It shows you what you put in front of it."*

| Mirror | AI |
|---|---|
| Reflects what stands before it | Reflects patterns absorbed from human-generated data |
| Distorts slightly — angle, quality, curvature | Distorts slightly — bias, gaps, hallucination |
| Cannot show you what isn't there | Cannot generate knowledge beyond what it has seen |
| Passive — needs someone to look | Passive — needs a prompt to respond |
| Shows you yourself, whether you like it or not | Surfaces your assumptions back to you |
| The reflection is not the person | The output is not the truth |

**The limit of this metaphor:** A mirror has no opinion about what it reflects. AI shapes, compresses, and recombines — it is not purely passive. But the core holds: what comes out is a function of what went in, including all its distortions.

---

## AI is a Translator

> *"Something is always lost. Something is always added."*

| Translator | AI |
|---|---|
| Takes meaning in one language, renders it in another | Takes a prompt in one form, renders a response in another |
| Fluent in many languages, native in none | Trained on many domains, expert in none |
| Loses nuance in translation | Loses precision in generation |
| Adds the translator's own cadence and word choices | Adds the model's own patterns and tendencies |
| Can translate idioms that have no direct equivalent | Can approximate concepts it has never been explicitly taught |
| The translation is not the original | The output is not the source material |
| A bad translator fills gaps with guesses | A hallucinating model fills gaps with confident fabrication |

**The limit of this metaphor:** A translator moves between fixed, existing languages. AI is also generating — not just converting. But the translator lens is useful for thinking about loss of fidelity, and about how fluency is not the same as understanding.

---

## AI is an Apprentice

> *"It learned by watching. It does not know why."*

| Apprentice | AI |
|---|---|
| Learned by observing masters, not by understanding principles | Learned by pattern-matching on examples, not by reasoning from axioms |
| Can reproduce the master's technique faithfully | Can reproduce expert outputs with high fidelity |
| Cannot explain *why* a technique works, only that it does | Cannot reliably explain its own reasoning |
| Improves with more examples and feedback | Improves with more training data and RLHF |
| May inherit the master's bad habits | Inherits biases present in training data |
| Competent within the domain taught; lost outside it | Strong within training distribution; brittle at the edges |
| Has not truly internalized the craft | Has not truly understood — only approximated |

**The limit of this metaphor:** A real apprentice develops genuine understanding over time and eventually surpasses the master. Whether AI does this — or merely becomes a more accurate approximation — remains an open question.

---

## AI is an Oracle

> *"It answers. Whether it is right is a separate question."*

| Oracle | AI |
|---|---|
| Consulted for wisdom and answers | Queried for information and decisions |
| Speaks with authority regardless of certainty | Responds with confidence regardless of accuracy |
| Answers are interpreted, not taken literally | Outputs require human judgment to apply correctly |
| The question shapes the answer | The prompt shapes the output |
| Revered, and therefore dangerous to question | Trusted, and therefore dangerous when wrong |
| Cannot be held accountable | Accountability falls on the one who consulted it |
| Some prophecies are self-fulfilling | Some AI outputs shape the reality they describe |

**The limit of this metaphor:** Oracles were mystical and intentionally obscure. AI is deterministic (given a fixed input and seed) and attempts to be clear. But the epistemic dynamics — unverifiable authority, interpretation burden, over-trust — map uncomfortably well.

---

## AI is a Map

> *"The map is not the territory."*

| Map | AI |
|---|---|
| A simplified representation of a complex reality | A compressed model of patterns in human knowledge |
| Useful precisely because it leaves things out | Useful precisely because it generalizes |
| Built from surveys taken at a point in time | Built from data with a training cutoff |
| Accurate in well-surveyed areas; blank or wrong at the edges | Reliable on common topics; unreliable on rare or recent ones |
| Cannot capture everything — the choice of what to include is itself a decision | Cannot be neutral — the training data reflects choices and biases |
| You can get lost following a map | You can be misled following an AI |
| A map of London is not London | An AI's response about the world is not the world |

**The limit of this metaphor:** Maps are static artifacts. AI responds dynamically to queries. But the core epistemological warning is the same: the representation is not the thing, and mistaking one for the other is how you get lost.

---

## AI is a Slot Machine

> *"Pull the lever. See what comes out."*

| Slot Machine | AI |
|---|---|
| Same lever pull, different outcome each time | Same prompt, different output each time (temperature > 0) |
| The mechanism is hidden inside the box | The reasoning process is opaque — even to its makers |
| Intermittent reinforcement keeps you pulling | Variable output quality keeps you prompting |
| Occasionally delivers a jackpot | Occasionally delivers a genuinely brilliant response |
| Near-misses feel meaningful but are noise | Plausible-sounding wrong answers feel like progress |
| Designed to be engaging, not to serve you | Optimized for human approval, not for truth |
| The house sets the odds | The training process sets the priors |

**The limit of this metaphor:** A slot machine has no model of the world — it is pure randomness dressed as reward. AI is doing something more than that: it is compressing and interpolating over real structure. But the behavioral dynamic — the variable reward loop, the opacity, the engagement trap — maps uncomfortably well.

---

## Contributing

Have a metaphor that clicks? Open a PR. The bar is simple: the table rows should be specific, honest, and a little surprising.
