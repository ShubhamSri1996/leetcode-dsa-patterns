# dsa-patterns

Data structures and algorithms — Python solutions organized by the underlying
pattern, with notes on approach, complexity, and the gotchas that mattered.

The goal of this repo isn't to collect accepted solutions. It's to build a
reference I can revise from — one where the pattern comes first and each
solution explains why the approach works, not just what the code does.

## Structure

Each topic lives in its own folder:

```
topic-name/
├── README.md       # the pattern playbook for this topic
├── _patterns.md    # reusable templates I keep coming back to
└── NNNN-slug.py    # individual solutions, numbered by problem ID
```

## What each solution file contains

Every solution opens with a short header covering:

- The problem, restated in my own words
- The approach — the key insight that makes it work
- Time and space complexity
- The gotcha — what tripped me up or what needed careful thought

If a problem doesn't teach me something worth writing down, it doesn't go
in here.

## Language

Python 3. Solutions aim for readability first, micro-optimization last.
