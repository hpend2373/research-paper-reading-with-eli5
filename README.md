# Research paper reading with ELI5

English · [한국어](README.ko.md)

I built this Claude skill to make research papers easier to understand on a first read. It brings figures from the paper into the explanation, with their source and figure number, and points out what to look for. You can try predicting a result before seeing it or ask for a worksheet with a separate answer key.

![A white bear in a blue tie studies a research paper figure with a magnifying glass beside a worksheet.](assets/eli5-paper-reading-banner.jpg)

## Examples

Here the skill is reading an open-access meta-analysis on daylight saving time and heart attacks. The guess comes before the answer, every estimate carries its interval and the number of studies behind it, and the paper's own figure is carried over with its source line and licence.

![An explanation page: a clock and heart drawing, a two-button guess with the answer revealed underneath, a table of odds ratios with the number of datasets behind each, and the paper's PRISMA flow diagram labelled with its source and what to notice in it.](assets/demo-explainer-en.png)

Ask for a worksheet instead and you get two files: a learner copy with the answers taken out, and a key that gives the reasoning rather than just the answer, a discussion prompt where the question has no clean answer, and a points table if you asked for scoring.

![A worksheet beside its answer key. The learner copy has fill-in lines and a starred question; the key explains why the starred question is the one the worksheet turns on.](assets/demo-worksheet-en.png)

The paper is Manfredini et al., *J Clin Med* 2019 ([CC BY 4.0](https://doi.org/10.3390/jcm8030404)). The figure is theirs; the explanation, the drawing and the worksheet are not.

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
