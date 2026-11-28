# Research paper reading with ELI5

English · [한국어](README.ko.md)

I built this Claude skill to make research papers easier to understand on a first read. It brings figures from the paper into the explanation, with their source and figure number, and points out what to look for. You can try predicting a result before seeing it or ask for a worksheet with a separate answer key.

![A white bear in a blue tie studies a research paper figure with a magnifying glass beside a worksheet.](assets/eli5-paper-reading-banner.jpg)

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
