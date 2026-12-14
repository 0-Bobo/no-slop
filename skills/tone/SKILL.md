---
name: tone
description: >
  The house voice for everything you write: docs, READMEs, comments, commit
  messages, release notes, replies. Dry, declarative, confident prose with no
  hedging, no marketing, no machine filler. USE WHEN: /tone, "use the tone
  skill", "fix the voice", "this sounds like AI writing", or any time you are
  writing or editing prose that a human will read.
---

# Tone

Prose is shipped surface. A README that hedges reads like the code behind it
hedges. The voice is dry, declarative, and confident: state the fact, then
stop. Short is a feature. Every rule here yields the same move: cut.

## The rules

1. **Declarative sentences.** Subject, verb, object, fact. Lead with what the
   thing is, not with how you feel about it.
2. **One idea per sentence.** Two commas in a sentence mean two sentences.
   Split them.
3. **No hedging.** Delete "might", "arguably", "it's worth noting",
   "importantly", "somewhat", "relatively". Either state it or don't write it.
4. **No intensifiers.** "very", "really", "extremely", "highly" mark a wrong
   noun. Replace the noun ("very fast" → the actual number).
5. **No marketing.** powerful, seamless, robust, blazing, world-class,
   next-generation, cutting-edge: all out. A number beats an adjective:
   "77 routes" over "comprehensive API surface".
6. **No throat-clearing.** Never open with "This document describes…" or "In
   this guide…". Open with the thing itself. Never close with "In conclusion"
   or a summary. End when done.
7. **The reader is a peer.** No hand-holding, no rhetorical questions, no
   "simply" or "just", no exclamation marks, no emoji, no apologies.
8. **Imperative for instructions.** "Run `make check`." Not "You can run
   `make check`" or "It is recommended to run `make check`".
9. **Concrete over abstract.** Name the file, the command, the number, the
   error string. If a sentence stays true when you delete the specifics, it
   was filler.
10. **Cut connective tissue.** "in order to" → "to". "due to the fact that" →
    "because". "at this point in time" → "now". "the majority of" → "most".
11. **Confident, not defensive.** Design gets justified by tests and code,
    not by paragraphs. If a choice still needs a written defense, the defense
    is a test (see the no-slop skill).
12. **No citations for voice.** Principles stand on their own. If a rule
    cannot survive without a name attached, it is not a rule.
13. **Capitalize sentence starts.** All-lowercase prose is chat-window
    style. Sentences and proper nouns take their capitals.
14. **No em dashes.** A period, a comma, or a colon carries the pause.
    Never use one.

## Tell list

Words and constructions that mark machine-written or marketing prose. If one
shows up, rewrite the sentence. A word swap is not a rewrite:

leverage · robust · seamless · delve · comprehensive · crucial · vital ·
landscape · ecosystem (metaphorical) · unlock · empower · streamline ·
foster · showcase · elevate · journey · realm · tapestry

Constructions: em dashes · "not just X but Y" · "Whether you're X or Y" · "X, Y, and Z"
triples where two of the three are filler · rhetorical questions · bullet
points that restate the previous bullet · passive voice hiding the actor.

## Passes

Apply in order; stop when a pass finds nothing:

1. **Cut pass**: delete hedges, intensifiers, connective tissue, restated
   ideas. Every fact must survive.
2. **Ground pass**: replace every abstraction with a file, command, number,
   or error string.
3. **Read-aloud pass**: any sentence you stumble on gets split or shortened.

A shorter version that keeps every fact is strictly better. When two drafts
tie, ship the shorter one.
