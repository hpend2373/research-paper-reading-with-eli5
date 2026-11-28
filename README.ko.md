# ELI5로 연구 논문 읽기

[English](README.md) · 한국어

논문을 처음 읽을 때 핵심 내용을 쉽게 이해할 수 있도록 만든 Claude 스킬입니다. 논문의 실제 그림을 가져와 어디를 보면 되는지 설명하고, 그림 번호와 출처를 함께 표시합니다. 결과를 보기 전에 먼저 예상해 볼 수 있고, 원하면 학습지와 정답·해설도 따로 만들 수 있습니다.

![파란 넥타이를 맨 흰 곰이 돋보기로 논문 그래프를 살펴봅니다. 옆에는 워크시트가 놓여 있습니다.](assets/eli5-paper-reading-banner.jpg)

## 예시

공개 논문 한 편(서머타임과 심근경색 메타분석)을 읽은 결과입니다. 답보다 추측이 먼저 나오고, 모든 추정치에 신뢰구간과 그 뒤에 선 논문 수가 함께 붙으며, 논문의 실제 그림을 출처와 라이선스를 달아 가져옵니다.

![설명 페이지. 시계와 심장 그림, 두 개의 버튼으로 먼저 맞혀보는 장치와 그 아래 공개되는 답, 자료 수를 함께 적은 오즈비 표, 그리고 출처와 볼 곳을 달아 가져온 논문의 PRISMA 흐름도가 있습니다.](assets/demo-explainer-ko.png)

학습지로 달라고 하면 두 개의 파일이 나옵니다. 답을 비운 학생용과, 답만이 아니라 근거를 적고 답이 갈리는 지점에는 토론 발문을, 요청했을 때만 배점표를 담은 교사용입니다.

![학습지와 정답지가 나란히 있습니다. 학생용에는 빈칸과 별표가 붙은 문항이 있고, 정답지는 그 별표 문항이 왜 전체의 축인지 설명합니다.](assets/demo-worksheet-ko.png)

예시에 쓴 논문은 Manfredini 외, *J Clin Med* 2019입니다([CC BY 4.0](https://doi.org/10.3390/jcm8030404)). 그림은 저자들의 것이고, 설명과 삽화와 학습지는 저자들의 것이 아닙니다.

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
