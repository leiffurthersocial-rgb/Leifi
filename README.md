# Leifi

A conversational assistant in a single HTML file. No build step, no server, no
API key, no network requests — open `index.html` in a browser and it works.

## Running it

Double-click `index.html`, or serve the folder:

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## What it can actually do

- **Arithmetic** — a real recursive-descent parser (not `eval`): precedence,
  nesting, powers, factorials, roots, logs, trig, percentages, implicit
  multiplication, constants, and number words ("twenty five plus seventeen").
  It builds a tree rather than folding as it goes, so it can replay the
  evaluation one step at a time and show its working
- **Number theory** — primality, prime factorisation, gcd/lcm, Fibonacci,
  Roman numerals, base conversion
- **Sequences** — detects arithmetic, geometric, Fibonacci-style, quadratic and
  square patterns, and explains the rule it found
- **Units and dates** — length, mass, volume, speed, data, area, temperature;
  days until a date, weekday of a date, gaps between dates
- **Text** — letter and word counts, reversal, palindromes, anagrams, case
- **Reference** — a local knowledge base of ~57 topics across science, maths,
  computing, economics and philosophy, with a second layer of detail behind
  "tell me more"
- **Geography** — the capital of every UN member state, in both directions,
  with notes where the honest answer is "it's split"
- **Conversation** — remembers your name, job, location and preferences for the
  length of a chat; resolves follow-ups like "why?", "go on", "are you sure?";
  can summarise what you have talked about
- **Riddles** — it marks your answer, gives hints when you ask, and keeps
  track of the one in play
- **Pictures** — ask it to draw something and it composes emoji onto a canvas
  from a seeded layout. A toy, and it says so.

It has no internet access, so it says so rather than inventing live data.

## Quality-of-life

Light / dark / system themes (remembered), multiple saved conversations,
Markdown rendering with copy-able code blocks, streaming responses with a stop
button, regenerate, Markdown export, and full keyboard control:

| Shortcut | Action |
| --- | --- |
| `Enter` / `Shift`+`Enter` | Send / newline |
| `Ctrl`/`⌘`+`K` | New chat |
| `Ctrl`/`⌘`+`B` | Toggle sidebar |
| `Esc` | Stop generating |
| `↑` (empty box) | Edit last message |

Conversations live in `localStorage` and never leave the browser.

## How it works

Each turn runs through one pipeline: preprocess (normalise, expand
contractions), analyse (tokens, question type, sentiment), absorb any facts the
user disclosed, then let every registered skill score the turn. The highest
confidence wins, and a voice layer adds variation — but only to conversational
answers, never to a calculation.

Adding a capability means registering one more skill; because matching is by
score rather than by order, a new skill cannot break an existing one.

```js
skill("my-skill", ctx => {
    if (!/pattern/.test(ctx.ex)) return null;
    return { score: 90, exact: true, topic: "thing", text: "..." };
});
```

Set `exact: true` for deterministic output so the variation layer leaves it
alone.
