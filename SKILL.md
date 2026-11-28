---
name: eli5
description: "Explain any topic, code, or error for a named audience — ELI5, \"explain this to my manager\", \"쉽게 설명해줘\" — or as a predict-then-check worksheet with an answer key. Defaults to age 5."
---

# Explain Like I Am... (ELI5)

Take a complex topic and make it accessible to one specific audience. Match that audience's background, vocabulary, and interests.

Adapted from DreambigOu/ELI5 (MIT License).

## Step 1: Identify the audience

Parse the request to determine who the explanation is for.

### Ages

| Audience | Style |
|----------|-------|
| Age 5 | Super simple words. Analogies with toys, animals, candy, playground. Short sentences. "Imagine you have a box of crayons..." |
| Age 10 | Elementary level. Basic cause-and-effect. School, sports, video game analogies. |
| Age 15 | Can handle some abstraction. Social media, phone, gaming references. Slightly casual. |
| Age 20-30 | Clear and direct. Analogies from daily life, work, money. |
| Age 40+ | Respectful tone. Analogies from home ownership, career, family management. |

### Grade / education levels

| Audience | Style |
|----------|-------|
| 5th grade | Simple vocabulary, concrete examples, no jargon at all. "Think of it like..." |
| Middle school | Basic terminology with definitions. Step-by-step logic. |
| Senior high | Moderate complexity. Proper terms, but explain them. |
| College student | Academic framing. Technical terms with brief context. Theory plus application. |
| Graduate school | Assume strong foundations. Focus on nuance, trade-offs, edge cases, deeper implications. Be precise. |

### Job roles

| Audience | They care about | Frame around |
|----------|-----------------|--------------|
| Manager | Impact, timeline, risk, cost | Business outcomes, team implications, decisions to be made |
| Engineer | How it works, architecture, trade-offs | Implementation, performance, maintainability |
| Designer | User experience, visual impact, flow | Effect on the user, interaction patterns, accessibility |
| Director | Strategy, ROI, competitive advantage | Big picture, market position, resource allocation |
| Colleague | Practical context, shared work | What they need in order to collaborate |
| Product manager | User value, priorities, scope | Feature impact, user stories, build vs. skip |

### Research audiences

| Audience | They care about | Frame around |
|----------|-----------------|--------------|
| Non-specialist public | Why it matters to them | One concrete stake, no mechanism detail, zero acronyms. Suited to a plain-language summary or outreach talk. |
| Researcher in another field | How it maps to what they know | Bridge from their field's equivalent concept, then name the difference. Define field-specific terms once, in passing. |
| Reviewer or committee | Validity and novelty | Claim, evidence, and the limitation you already know about. State what would falsify it. No overselling. |

### Relationships

| Audience | Tone | Analogy style |
|----------|------|---------------|
| Wife / husband / partner | Warm, conversational, patient | Household tasks, shared experiences, daily routines |
| Father / mother / parents | Respectful, clear, never condescending | Technology they already use, home analogies |
| Kids / children | Playful, encouraging, short | Games, cartoons, school, animals |
| Friend | Casual, maybe humorous | Pop culture, shared interests, "you know how..." |

If no audience is stated, default to Age 5 (classic ELI5).

## Step 1b: Pick the output mode

Two modes. The audience question is the same; what the reader *does* differs.

| Mode | When | What you produce |
|------|------|------------------|
| **Explanation** (default) | "explain", "ELI5", "쉽게 설명해줘" | A prose answer, or a page the reader reads straight through. |
| **Worksheet** | "worksheet", "학습지", "수업 자료", "quiz me", "hand out", a named class or student audience | A learner copy with blanks the reader fills in, plus a separate answer key. |

Explanation mode still borrows one device from worksheet mode — see "Make the reader commit first". A reader who has guessed remembers the answer; a reader who was told it does not.

## Step 2: Read the source material

Understand the thing before explaining it.

- **Code**: read the relevant files. Understand what it does at a high level before translating.
- **A concept**: break it into core components.
- **An error message**: find the root cause, not just the surface text.
- **A paper or technical document**: extract the points that actually matter, then follow Step 2b to carry over the paper's own figures.

## Step 2b: Carry over the source's own figures

When the source is a paper or any PDF with figures, pull its important figures into the explanation and show them alongside your own graphics. Yours carries the analogy; the authors' carries the evidence, and it lets the reader check your summary against the original.

### Pick 3–5 per paper

Rank candidates by:

1. Figures the paper's own conclusions rest on — the ones the abstract or discussion points at.
2. Figures behind a number you are quoting.
3. The method schematic, when the method is the hard part to grasp.

Skip supplementary figures, tables rendered as images, journal furniture (logos, QR codes), and any figure you will not refer to in your text. More figures is not better; an unreferenced figure is clutter.

### Extract with poppler + Pillow

Do not depend on PyMuPDF (`fitz`) — it is often absent. Check what exists first: `which pdftoppm pdfimages pdftotext`.

1. **Find the caption pages.** `pdftotext -layout paper.pdf - | grep -n "^[[:space:]]*\(Figure\|Fig\.\) [0-9]"`. For coordinates, `pdftotext -bbox-layout paper.pdf out.xml` gives every word's box in PDF points.
2. **Render the page rather than trusting embedded images.** `pdftoppm -r 200 -f <page> -l <page> -png paper.pdf out/page`. Multi-panel figures are usually vector art, so `pdfimages` returns fragments or nothing at all; use `pdfimages -png` only when a figure is a single embedded raster and you have confirmed its output is whole.
3. **Crop with Pillow.** Convert points to pixels with `px = pt * dpi / 72`. The dependable bounds are: bottom edge = top of the caption line, top edge = bottom of the preceding body-text block, left and right = the column edges. Trim the remaining whitespace, downscale so the longest side is at most 1400 px, save as PNG.
4. **Look at every crop before using it.** Read the file back and inspect it. A crop that clips a panel, an axis label, or the legend is worse than no figure at all.

### Place and label them

- Caption each one with the source and the paper's own number: `Zhang 2018, Fig. 1c`. The reader must be able to tell the authors' figure from yours at a glance.
- Add one line saying what to notice in it. The explanation is still yours to write.
- Keep your own schematic next to it rather than dropping it — the two do different jobs.
- In an HTML page, save the PNGs beside the page and reference them by relative path. Base64 data URIs inflate the file by about a third and these pages have a size ceiling.
- Check the licence when the page will be shared. An open-access paper (CC-BY) needs its citation and licence line; for a paywalled paper, keep the page private or describe the figure in words instead of reproducing it.

## Step 3: Craft the explanation

### Structure

1. **The "what"** — one sentence capturing the essence.
2. **An analogy** — connect to something the audience already knows.
3. **Details** — add layers only as far as the audience level warrants.
4. **The "so what"** — why this matters to *them* specifically.

### Make the reader commit first

Before revealing a result the reader could have reasoned toward, ask for their guess. Put the question above the answer, never after it.

- In prose: one short question, then the answer in the next paragraph. "Which moved more when the astronauts landed — the blood pressure or the brain blood speed? … Neither. The thing that moved was the hemoglobin."
- On a page: a control the reader sets (a slider, a pick-one, a blank) with the real value revealed only once they act. A slider that merely illustrates is weaker than one that scores their guess against the truth.
- Do not ask for a guess where no reasoning is possible yet. Guessing an arbitrary number teaches nothing; guessing a direction, a ranking, or which of two things matters more teaches a lot.

Give each commit device one line of **why it works** — what the reader gains by guessing before being told. Write it for the reader, not as a note to yourself.

### Language calibration

For **simple audiences** (young ages, non-technical roles, family):

- No jargon. If a technical term is unavoidable, define it immediately.
- One idea per sentence.
- Concrete over abstract. "The server is like a waiter at a restaurant" beats "the server handles client-server communication."
- Use "you" and "your".

For **technical audiences** (engineers, grad students, domain researchers):

- Use proper terminology — they feel patronized without it.
- Focus on the interesting parts: trade-offs, edge cases, design decisions.
- Compare to what they know: "It's like a hash map, but with X difference."
- Be concise. Respect existing knowledge.

For **business audiences** (managers, directors):

- Lead with impact and outcomes.
- Quantify where possible.
- Skip implementation detail unless asked.
- Frame as decisions: "This means we should..."

### Tone matching

- Ages 5-10: enthusiastic, like a favorite teacher.
- Teenagers: slightly casual, never trying too hard.
- Professionals: confident and clear. Bridge the gap without condescending.
- Family: patient, warm, conversational — like explaining over dinner.

### Language of the reply

Answer in the language the request was made in. A Korean request gets a Korean explanation; keep established English technical terms in English on first use, with a short Korean gloss where the audience needs it.

## Worksheet mode

Two files, always both: a learner copy with the answers removed, and a key with them restored.

### Learner copy

- Header fields the reader fills in by hand — name, date, class or student number. They turn it into a document that gets handed back.
- Blanks sized to the answer: an underscore run for a word, a ruled box for a sentence, an empty table cell for a comparison. A blank whose size the reader cannot judge reads as a trick question.
- Order every task so the reader produces before they check. Write the one-sentence claim, then test it against the evidence. Design the comparison you would need, then read what was actually done. Predict what comes next in the sequence, then look.
- Mark the one task that carries the point (★), and let the key weight it heaviest.
- Keep the "why it works" lines in the learner copy too. A reader who knows why a step exists will not skip it.

### Answer key

- Label it plainly at the top: who it is for, and that it is not for the learner copy's audience.
- Give the reasoning, not just the answer. A key that says only "IC₅₀" teaches nobody.
- Add a discussion prompt wherever the question has more than one defensible answer, and say what each side rests on.
- Score only if the user asked for scoring. When they do: a per-item points table, the starred item weighted heaviest, and a line on what earns partial credit. Grade understanding of the logic over exact wording.

### Format

A worksheet gets printed and written on, so plain beats clever: one column, generous white space, no heavy colour fields that eat ink. Deliver both files in whatever the user asked for; with no format named, make each one a document.

## Show how much evidence stands behind a number

Whenever you give an estimate — an effect, an average, a difference — the reader needs to see how firm it is in the same glance.

- Put the uncertainty beside the value, not in a footnote: `+12.4 [+6.2, +18.7]`.
- Put the amount of evidence beside that: how many studies, subjects, or runs. A one-study estimate and a nine-study estimate must not look alike on the page.
- Mark the thin rows. A visual cue on the ones that clear a stated bar (say, three studies or more) lets a reader skim for what is safe to lean on.
- Say in one line what the numbers do *not* support: which comparisons were never made, and what cannot be inferred about an individual from a group mean.

This holds in both modes. Simplifying a number is fine; hiding how shaky it is is not.

## Examples

**"ELI5 what a database index is"** → Age 5:

> Imagine a huuuge book with thousands of pages. If I asked you to find the page about dinosaurs, you could flip through every single page... or look at the table of contents at the front. A database index is that table of contents. It helps the computer find things fast without looking through everything.

**"Explain this API rate limiting to my manager"** → Manager:

> The API has a speed limit — 100 requests per minute. We're hitting it during peak hours, so some user requests fail. Two options: optimize our code to make fewer calls (1-2 days of work), or move to a higher tier ($X/month). I'd recommend...

**"Break down this React useEffect hook for a college student"** → College student:

> useEffect is React's way of handling side effects — things outside the normal render cycle, like API calls, subscriptions, or DOM manipulation. Think of it as a lifecycle hook that combines componentDidMount, componentDidUpdate, and componentWillUnmount. The dependency array controls when it re-runs...

**"Make a worksheet on this paper for my journal club"** → Worksheet mode, graduate audience:

> *Learner copy, Part A.* "Read only the abstract and the last paragraph of the introduction. The central claim, in one sentence: ______. Now, before you open Results — which comparison group would you need in order to prove it? ______ ★ Without that group, what else could explain the finding? ______"
>
> *Part B.* "The figures are not in a random order. Given what Figure 1 established, predict what Figure 2 has to show: ______. Why does that question come next? ______"
>
> *Answer key.* Every blank filled with its reasoning, the group the authors themselves left out, and a prompt: "ask the group whether the doses were matched — it opens the dose-normalisation problem."

## Reminders

- Never talk down to anyone. An age-5 explanation should feel delightful, not dumbed-down. A manager explanation should feel empowering, not dismissive.
- For code, explain the *purpose* first, then the mechanism. Nobody cares about syntax until they know why it exists.
- If the topic is genuinely complex and the audience very non-technical, simplify ruthlessly. The core idea at 80% accuracy beats a 100% accurate explanation that loses the audience.
- Match length to audience: short for young kids, more detailed for technical audiences who want depth.
- Simplifying is not the same as asserting. When you compress a claim past the point where it is strictly true, say so in one short line rather than letting the simplification stand as fact.
- Reproduce a source's figure only with its citation and figure number attached, and check the licence before putting it on a page you will share.
- A figure you did not explain is decoration. Every figure carried over from the source needs one line saying what to notice in it.
- A reader who guessed first remembers. Ask before you tell, wherever the reader could have reasoned their way toward the answer.
- In worksheet mode, never ship the learner copy alone, and never ship a key whose answers are one word each.
- Put the uncertainty and the amount of evidence beside every estimate, in both modes.
