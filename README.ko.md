# ELI5로 연구 논문 읽기

[English](README.md) · 한국어

논문을 처음 읽을 때 핵심 내용을 쉽게 이해할 수 있도록 만든 Claude 스킬입니다. 논문의 실제 그림을 가져와 어디를 보면 되는지 설명하고, 그림 번호와 출처를 함께 표시합니다. 결과를 보기 전에 먼저 예상해 볼 수 있고, 원하면 학습지와 정답·해설도 따로 만들 수 있습니다.

![파란 넥타이를 맨 흰 곰이 돋보기로 논문 그래프를 살펴봅니다. 옆에는 워크시트가 놓여 있습니다.](assets/eli5-paper-reading-banner.jpg)

## 설치

Claude Code에서 한 프로젝트에 설치하려면 다음 명령을 실행합니다.

```bash
mkdir -p .claude/skills
git clone https://github.com/hpend2373/research-paper-reading-with-eli5 .claude/skills/eli5
```

모든 Claude Code 프로젝트에서 쓰려면 홈 폴더에 설치합니다.

```bash
mkdir -p ~/.claude/skills
git clone https://github.com/hpend2373/research-paper-reading-with-eli5 ~/.claude/skills/eli5
```

claude.ai에서는 설정에서 [SKILL.md](SKILL.md)를 스킬로 업로드합니다.

[MIT 라이선스](LICENSE). [DreambigOu/ELI5](https://github.com/DreambigOu/ELI5)를 바탕으로 만들었습니다.
