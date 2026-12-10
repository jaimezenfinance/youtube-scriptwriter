# Phase 9b — Teleprompter, visual cues and production deliverables

## What gets delivered when a script is closed

1. **Annotated script** — `[CODE]_short-title_vN.md`, with "Chapter slides" and "Verified data" at the end.
2. **Teleprompter file** — `TP_[CODE]_short-title_vN.txt`, only the text to read.
3. **Rendered captions and panels** — `Captions_[CODE]_vN.zip` (if code execution is available; otherwise a design-tool prompt).
4. **Production checklist** — built from the cues actually in the script; into the task manager if connected, else at the end of the deliverables file.

## Teleprompter `.txt` — strict rules

- Plain text only. No Markdown, no brackets, no timestamps, no cues.
- Each section label in CAPS on its own line, then a blank line, then the text.
- Inside a section, a single line break between sentences (no blank line). Two blank lines between sections.
- Straight quotes, no emojis.
- **No verification marks of any kind.** Unconfirmed data → `[NUMBER]` or `[DATA]`, no comment.

**Line break vs ellipsis** — both mark a pause, they're not interchangeable:
- **Line break** = boundary between two complete sentences or ideas. Also to split a very long sentence joined by "and" or a comma when each half stands alone.
- **Ellipsis (`...`)** = a breath or effect *within* one sentence: before a reveal or punchline, before a contrast turn ("but"), before a quote.
- Test: if splitting leaves one half grammatically incomplete, or kills the rhythm of one idea, use an ellipsis.

Examples:
- `That document is your relationship history... with employers.` → ellipsis, punchline before the key word.
- `It's free, and you request it yourself... your company doesn't.` → ellipsis, contrast within one idea.

**Labels (in order)**:

```
HOOK

INTRO

BLOCK 1 — <SHORT TITLE>

BLOCK 2 — <SHORT TITLE>

BLOCK 3 — <SHORT TITLE>

BLOCK 4 — <SHORT TITLE>
(only if there are 4)

CLOSE

SERIES
```

`CLOSE` is one continuous section, with no trace of its three internal moments.

**Checklist before writing the .txt**
- [ ] One line per complete sentence, no blank lines inside a section
- [ ] Ellipses only inside a sentence
- [ ] Two blank lines between sections
- [ ] Zero brackets except `[NUMBER]`/`[DATA]`, zero timestamps, zero cues
- [ ] Zero verification marks
- [ ] Every ordinal has its earlier announcement

## Visual cues (annotated script only)

| Cue | What it is |
|---|---|
| `[CAPTION: "KEY PHRASE"]` | Full-screen card repeating a key phrase the creator says, word for word (also numbered tips: "1 · BUDGET"). 3-6 per video, not everything. |
| `[CAPTION-LIST: "IN TODAY'S VIDEO" · 1 ... · 2 ... · 3 ...]` | Mandatory in the hook. Block summaries in 2-4 words, line by line. |
| `[SPLIT-SCREEN: pill "..." · crossed "..." → "..." · subtext "..."]` | Mandatory in the hook; elsewhere only for myth → reality, numbers better seen than heard, or lists of 2-3, max 2 more per video. Never on personal stories or emotional moments (full-screen camera there). Omit the parts a panel doesn't use. |
| `[SCREENSHOT: description]` | Real material: a message, document, official site. Always anonymised, one sentence underlined in the accent color. With permission if it's someone's message; otherwise recreated. |
| `[DRAW-NUMBERS: description]` | The creator writes a calculation or diagram by hand (tablet, whiteboard). For anything with numbers. |
| `[BLOCK-SLIDE: N]` | Block header slide, fixed template. |
| `[CTA-MID]` | Mid-video CTA with a link caption. |
| `[LOOP CLOSED]` | Where a block's re-hook loop is resolved. |
| `[SHORT]` | Fragment that can work as a Short. |

**Golden rule**: numbers → `[DRAW-NUMBERS]`; real material → `[SCREENSHOT]`; a phrase to remember → `[CAPTION]`.

**Fixed edit elements (no cue)**: lower third with name and credential at block 1, like/subscribe animation after the first value moment, clickable end card on SERIES, CTA lower third.

**Thread with the thumbnail**: the thumbnail's object is reused in the video as a recurring graphic when the thumbnail text is said.

## Rendering captions (automatic if code can run)

When the annotated script is closed, render all captions yourself without being asked and deliver `Captions_[CODE]_vN.zip`: one 5-second MP4 per caption + a PNG of its final frame, numbered in order of appearance.

- 1920x1080, 30 fps. Flat background in the profile's **main color**. Headline font from the profile, all caps, centered, max 2 lines. At most one word in the **accent color**.
- Shadow on all text in the profile's **dark color**, offset down-right (~4.5% of font size), entering with each word.
- Animation: words one by one (0.12 s apart, soft upward slide), lists line by line; the full phrase stays until 5 s.
- If web fonts are blocked in the environment, try `npm pack @fontsource/<font-name>` to get the font file.

Without code execution, give this prompt for a design tool:

```
Design a series of full-screen captions for a 16:9 YouTube video (1920x1080). Each caption is one phrase.
Style: flat [MAIN COLOR] background, [FONT] all caps, centered, very large, readable on mobile. At most one word per caption in [ACCENT COLOR]. Soft [DARK COLOR] drop shadow.
Animation: words enter one by one (slight upward slide, 0.12 s apart); the full phrase stays until 5 s. No exit animation.
Export each caption as a 5-second MP4 and a PNG of the final frame, numbered in order.
Captions (accent word between asterisks):
1. [PHRASE]
2. [PHRASE]
```

## Split-screen panel (render)

The creator's shot moves to a frame on the right; on the left, animated text reinforces what they say. The graphic doesn't decorate: it makes the idea land and stick.

- Render with the captions: 5-second MP4, 30 fps, 1920x1080, + PNG of the final frame, in the same zip and numbering.
- **Canvas**: the profile's light/background color (not pure white).
- **Camera frame on the right**: x=1200→1840, y=140→940 (640x800, 4:5), 40 px rounded corners, filled with pure chroma green #00FF00 with no anti-aliasing on the edges, soft warm shadow below. Fixed for the whole 5 s.
- **Text on the left**: starts at x=140, never past x≈1080. Keep y>960 free for subtitles.
- **Colors**: pill in the dark color with light text; crossed-out phrase in grey with a strike line in the accent color; arrow in the accent color; main phrase in the text color with a light tint of the accent behind it; subtext in the dark color.
- **Type**: headline font for pill and main lines, lighter weight for subtext, no shadow.
- **Animation** (adjust to what the panel has): 0-0.5 s pill · 0.5-1.5 s belief · 1.5-2.2 s strike · 2.2-2.8 s arrow · 2.8-3.8 s correct phrase + highlight · 3.8-5 s subtext, then hold. Ease in-out, no bounces.
- **Editing**: panel on the top track with chroma key; the creator's shot below, scaled (~74%) and shifted right until the face is centered in the frame. No masks needed.

## Chapter slides

```
01 — <Block 1 title>
02 — <Block 2 title>
03 — <Block 3 title>
04 — <Close title: the question the CTA answers>
```

HOOK, INTRO and SERIES don't get a slide. The close slide is titled with the question the CTA solves (e.g. "04 — Is your plan ready?"). Titles 2-5 words.

## File naming

| Piece | Name |
|---|---|
| Annotated script | `[CODE]_short-title_vN.md` |
| Teleprompter | `TP_[CODE]_short-title_vN.txt` |
| Captions and panels | `Captions_[CODE]_vN.zip` |
| Launch kit | `LK_[CODE]_short-title_vN.md` |

Always `_vN`; every delivered change bumps the version.

## Production checklist

Never a fixed list: build it by going through the cues actually in the script. No "not applicable" lines.

- `[CAPTION]` / `[CAPTION-LIST]` → captions rendered (MP4 + PNG in the zip) and placed.
- `[SPLIT-SCREEN]` → one line each: panel rendered and the shot fitted into the frame in the editor.
- `[SCREENSHOT]` → one line per piece: get the material, anonymise, underline, ask permission if needed.
- `[DRAW-NUMBERS]` with invented example content → design the example + test it live before recording. With real material → its own line per piece: find, clean personal data, prepare the file.
- `[BLOCK-SLIDE]` → one line: block slides created.
- Fixed edit elements → one line: placed in the edit.
- Teleprompter → always last: text reviewed in the teleprompter app before recording.

When the creator asks for the teleprompter, also write the community posts and messaging-status texts (`10-launch-kit.md`) into their place and tell them in one line where they are.

➡️ Next: the creator records and edits. Then Phase 10 — launch kit (description, pinned comment, Shorts, posts).
