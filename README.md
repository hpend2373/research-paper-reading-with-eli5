# Research paper reading with ELI5

English · [한국어](README.ko.md)

I built this Claude skill to make research papers easier to understand on a first read. It brings figures from the paper into the explanation, with their source and figure number, and points out what to look for. You can try predicting a result before seeing it or ask for a worksheet with a separate answer key.

![A white bear in a blue tie studies a research paper figure with a magnifying glass beside a worksheet.](assets/eli5-paper-reading-banner.jpg)

## Examples

The paper and the numbers below are made up, to show the shape of the output rather than to quote any real study.

### Ask at the level you want

> **You:** ELI5 what a p-value is
>
> **Claude:** Imagine you flip a coin ten times and get nine heads. You'd start to wonder whether the coin is fair. A p-value answers one narrow question: *if the coin really were fair, how often would luck alone give me something this lopsided?* A small one means "that would be a strange thing to see from a fair coin." It does not tell you the coin is rigged, or how rigged.

> **You:** same thing, for a reviewer who works in machine learning
>
> **Claude:** It is the tail mass of the null sampling distribution beyond your observed statistic — roughly, how surprising your metric would be against a permuted-label baseline. The trap coming from ML: it is conditioned on the null being true, so it is not P(null | data), and it carries no effect size. A p of 0.001 at n=40,000 can sit on a difference nobody would ship.

### Guess before you see the answer

> **Claude:** The two arms were compared on accuracy and on time-to-converge. Before you read on — which do you think moved more?
>
> *(you guess)*
>
> **Claude:** Neither, as it turns out. Both barely moved. What moved was the variance between runs, which is a different claim from the one the abstract leads with.

In an HTML page this becomes a control you set yourself, with the real value revealed only once you act.

### A figure from the paper, labelled

```
Source figure · Author et al., J Example Physiol 2024, Fig. 2b
What to notice: the orange points fall below the dashed line only
after day 3 — later than the abstract implies.
doi:10.0000/example · CC BY 4.0
```

An open-access figure ships with its citation and licence line. A paywalled one gets described in words instead.

### A worksheet and its answer key

Learner copy:

```
2. Which comparison group would you need in order to prove the claim?  ★
   ____________________________________________________

   Why it works: writing the claim down first gives you an anchor.
   Every figure afterwards either serves that sentence or does not.
```

Answer key:

```
Q2 ★  The untreated but otherwise identical group. Without it,
      "the treatment did it" and "everyone improves over eight weeks"
      predict exactly the same data.

      Ask the group whether the two arms were dose-matched. It opens
      the dose-normalisation problem, which has no clean answer.
```

## Install

For one Claude Code project:

```bash
mkdir -p .claude/skills
git clone https://github.com/hpend2373/research-paper-reading-with-eli5 .claude/skills/eli5
```

For all Claude Code projects:

```bash
mkdir -p ~/.claude/skills
git clone https://github.com/hpend2373/research-paper-reading-with-eli5 ~/.claude/skills/eli5
```

On claude.ai, upload [SKILL.md](SKILL.md) as a skill in settings.

[MIT license](LICENSE). Adapted from [DreambigOu/ELI5](https://github.com/DreambigOu/ELI5).
