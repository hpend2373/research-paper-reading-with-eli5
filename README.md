# Research paper reading with ELI5

English · [한국어](README.ko.md)

A Claude skill that explains a topic for the audience you choose. When you bring it a research paper, it uses the authors' figures and asks readers what they expect to see before showing the results. It can also make a worksheet with a separate answer key.

![A white bear in a blue tie studies a research paper figure with a magnifying glass beside a worksheet.](assets/eli5-paper-reading-banner.jpg)

This is a fork of [DreambigOu/ELI5](https://github.com/DreambigOu/ELI5), extended for reading and teaching research papers.

```
"ELI5 전사인자가 뭐야"            → age-5 explanation, in Korean
"explain this paper to my PI"      → domain-researcher framing
"make a worksheet on this paper"   → learner copy + answer key, two files
```

## What this fork adds

The upstream skill calibrates an explanation to an audience. Four things were added for papers.

### 1. Carry over the paper's own figures

Your schematic carries the analogy; the authors' figure carries the evidence, and it lets the reader check your summary against the original. The skill picks 3–5 figures per paper by whether the paper's conclusions rest on them, extracts them with `poppler` + `Pillow` rather than PyMuPDF, inspects every crop before use, and captions each one with its source, its number in the paper, and one line on what to notice in it.

It also checks the licence first: an open-access figure ships with its citation and licence line, a paywalled one gets described in words instead.

### 2. Make the reader commit first

Before revealing a result the reader could have reasoned toward, ask for their guess, and put the question above the answer. On a page, that means a control the reader sets — a slider or a pick-one — with the real value revealed only once they act.

One guardrail: guessing an arbitrary number teaches nothing. Guessing a *direction*, a *ranking*, or *which of two things matters more* teaches a lot.

### 3. Worksheet mode

Two files, always both.

- **Learner copy** — header fields to fill in by hand, blanks sized to the answer, every task ordered so the reader produces before they check, and the one task that carries the point marked ★.
- **Answer key** — labelled with who it is for, the reasoning and not just the answer, a discussion prompt wherever the question has more than one defensible answer, and a points table only if you asked for scoring.

The design of this mode follows the hypothesis-and-reverse-design reading method: state the claim in one sentence, design the comparison *you* would need, then read what the authors actually did, then reinterpret the money plot knowing the gap.

### 4. Show how much evidence stands behind a number

Whenever an estimate appears, the uncertainty goes beside the value rather than in a footnote, and the amount of evidence goes beside that — how many studies, subjects, or runs. A one-study estimate and a nine-study estimate must not look alike on the page. A line says what the numbers do *not* support: which comparisons were never made, and what cannot be inferred about an individual from a group mean.

```
심박수   bpm   k=5   +2.8 [-1.3, +6.9]      ← thin
심박수   bpm   k=9   +12.4 [+6.2, +18.7]    ← stands on more
```

## Install

Claude Code, for one project:

```bash
mkdir -p .claude/skills
git clone https://github.com/hpend2373/research-paper-reading-with-eli5 .claude/skills/eli5
```

Or for every project:

```bash
mkdir -p ~/.claude/skills
git clone https://github.com/hpend2373/research-paper-reading-with-eli5 ~/.claude/skills/eli5
```

Then ask for an explanation and name your audience. With no audience named, it defaults to age five.

On claude.ai, upload `SKILL.md` as a skill in settings.

## Audiences it knows

Ages 5 through 40+; school grade through graduate school; manager, engineer, designer, director, colleague, product manager; non-specialist public, researcher in another field, reviewer or committee; partner, parent, child, friend.

It answers in the language you asked in, keeping established technical terms in their original form with a short gloss where the audience needs one.

## A note on simplifying

Simplifying is not the same as asserting. Where the skill compresses a claim past the point where it is strictly true, it says so in one short line rather than letting the simplification stand as fact.

## Licence

MIT. See [LICENSE](LICENSE). Adapted from [DreambigOu/ELI5](https://github.com/DreambigOu/ELI5), also MIT.
