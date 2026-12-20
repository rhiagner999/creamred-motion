---
name: creamred-motion
description: Build short Arabic motion-graphics videos in the cream-and-red kinetic-typography style studied from @ihsanalapsi.dev — code-rendered scenes, one accent colour, voiceover-locked Arabic headlines, card stacks, keyword CTA pill and a logo end card. Use when asked for a motion-graphics reel, an app/product/skill promo, a "video like ihsanalapsi", or any Arabic explainer where type and cards carry the message instead of a person or footage.
---

# creamred-motion

A working method for 12–90 second Arabic motion-graphics videos built **entirely from code**: no editing timeline, no After Effects, no stock footage. Every element on screen is drawn by the renderer — type, cards, phone mockups, patterns, even the cursor.

Every number tagged **(measured)** comes from frame-level analysis of 12 published reels (see `STYLE-ANALYSIS.md` for the per-video evidence and time codes). Everything tagged **(inferred)** is my reading of the pattern, not a measurement.

---

## When to use this

Use it for:

- a promo or explainer reel for an app, a paid skill, a tool, a service;
- "look what this does" videos where a screen recording would be boring;
- any vertical Arabic video where the sentence is the picture.

Do not use it for: raw screen recordings with sticker overlays, talking-head footage, documentary-style pieces, or anything that needs real footage. Those are a different format (see *Variants* at the end).

---

## The eight non-negotiables

1. **One video, one claim, one keyword.** The whole reel argues a single sentence and ends by asking for one word in the comments.
2. **One accent colour.** Red `#D90006` on cream `#EFEDE1`, or on near-black `#050505`. A client's brand colour replaces the red and nothing else changes.
3. **Typography is the picture.** The headline is the hero; cards and mockups are props that support it. Never let a card be bigger than the sentence it explains.
4. **Nothing appears that is not said.** Every text beat lands on the syllable that speaks it. If the voiceover doesn't say it, it doesn't get a beat.
5. **Everything is code.** Cards, UI screenshots, icons, halftone patterns, cursors — all rendered. No stock video, no photo of a monitor (that's the other format).
6. **Hard cuts, single directions.** No soft dissolves, no spin transitions, no zoom-punch. Elements enter from one side or scale up once and settle.
7. **One background per section.** Cream for reasoning and proof, near-black for the hook and the offer. The swap happens on a hard cut at a chapter boundary.
8. **End on a still card.** Logo mark + handle + keyword pill, held 1.3–3.0 s (measured) — long enough to screenshot.

---

## Format (measured)

| property | value |
|---|---|
| master | 1080×1920, 60 fps (11 of 12 files; one older file at 30 fps), H.264, AAC 48 kHz stereo |
| teaser length | 12.7 – 14.1 s |
| single argument | 23.3 – 46.5 s |
| full pitch | 59.8 – 89.5 s |
| cut rate | 12.9 – 21.3 cuts/min |
| average shot | 2.3 – 4.4 s |
| end-card hold | 1.3 – 3.0 s |

Square (1080×1080) and 16:9 (1920×1080) versions exist for the same content, but they are **re-composed, not letterboxed**: the square master measured a different layout and a two-line headline at 6.2 % of frame height, so it is a rebuild, not a crop.

---

## Palette (measured)

| role | hex | where it shows |
|---|---|---|
| cream base | `#EFEDE1` | full-frame background (85–86 % of corner pixels in two reels) |
| cream warm | `#E3DECA` | warmer variant used with card-heavy scenes |
| paper white | `#F8F8F0` | cards sitting on cream |
| ink | `#121212` | Arabic text on cream |
| near-black | `#050505` | dark sections, card gradients |
| accent red | `#D90006` | pills, underlines, icons, dot patterns (measured range `#D70006`–`#DB0007`) |
| deep red | `#9F000D` | card gradients, shadow tint |
| warm glow | `#963222` | the only light in dark scenes (soft radial behind the headline) |

Client work keeps the structure and swaps the accent: the Dietly spot measured `#43956D` green (with `#80CC5F` highlight) on `#F0EDE6`.

Rules: one accent per video. The accent is allowed on exactly three kinds of thing — the keyword pill, an underline/scribble under one word, and small UI marks (dots, checkmarks, cursor). Everything else is ink or paper.

---

## Typography (measured)

- **Headline glyph height: 65–95 px on a 1080-px frame = 6–9 % of frame height.** Two-line headlines use about 1.35× line height.
- **Secondary line: 25–55 px = 1.3–3 %.**
- **Latin micro-label: 14–18 px, uppercase, letter-spaced, = 0.7–0.9 %** (e.g. `AI PROMPT · RAW`, `Motion Graphics`).
- **Arabic face:** heavy neo-grotesque with flat terminals, short ascenders, closed counters — the family of IBM Plex Sans Arabic Bold / Alexandria Bold / Almarai Bold. Pick one and keep it for every video. (inferred family, measured weight and proportions)
- **Latin inside an Arabic line** is set in a bold grotesque (Inter/Helvetica weight), kept as an unbroken LTR run: `Claude Code`, `SKILL.md`, `$20`, `Adobe`.
- **Numerals stay Western** (`$20`, `24`, `01`), not Arabic-Indic.
- **Never letter-space Arabic.** Letter-spacing is a Latin-label device only.
- **Text column:** centred on the vertical axis, 78–84 % of frame width (measured side margins 5.6–10.4 % on vertical masters).

### Type hierarchy in practice

1. Headline — the spoken sentence, 1–2 lines, biggest thing on screen.
2. Support line — one short phrase that qualifies it, half the headline size.
3. Card text — 25–35 px, only legible-sized content, never a wall of text.
4. Micro-label — uppercase Latin, names the tool or the file (`CLAUDE CODE`, `SKILL.md`).

---

## Layout grammar

- **Centre axis, one group at a time.** A beat shows one idea: one card + one line, or two stacked cards + one line. Vertical position sits between 30 % and 60 % of the frame.
- **Cards** are the recurring prop: rounded 40–60 px, soft wide shadow, tilted in perspective, flying in from one side and settling — or arranged in a slow ring around the headline (measured: 9 tilted cards in a ring in the 12.7 s teaser). A card carries a real screenshot or a real UI built in the renderer — never a generic placeholder.
- **Persistent motifs**, at least one per video: red halftone dot circle, thin red arcs (1–2 px), a plus-sign micro-grid on the background, a 12-ray starburst, small scattered red dots, and the author's logo mark as a bottom-left watermark.
- **Pill badges:** white Arabic on red, fully rounded, 3–6 words, used for the keyword and for category labels.
- **A drawn cursor/hand** appears whenever a UI is being used, and only then.
- **Never** fill the frame edge to edge with content: leave the cream breathing at top and bottom (measured: nothing important sits above 12 % or below 88 % of the frame except backgrounds).

---

## Motion grammar

- **Entrance:** 200–400 ms, scale 0.92→1 with opacity 0→1, or a slide from one side with a small overshoot; then hold absolutely still.
- **Text reveal:** line by line, or word by word when the VO stresses the words; typing effect only for prompt/terminal text inside a card. A two-line headline often switches colour on the second line — ink first, accent red second (measured: «مهارات» / «الأمن السيبراني»).
- **Camera:** one slow push (100 %→105 %) across a section. Never shake, never handheld.
- **Backgrounds never freeze:** halftone and arcs drift 2–4 px/s behind everything, so a held frame still feels alive.
- **Beat length:** 1.5–3 s per text beat in talking sections (measured: 13–21 cuts/min with 2.3–4.4 s average shot).
- **Section change:** hard cut + background swap. That cut is the only punctuation the video has.

---

## Audio

- **One continuous voiceover** in the speaker's own dialect, reading exactly what the screen says. 9 of 12 studied reels have speech; the three 12–14 s teasers are music/SFX only (measured).
- **The bed never stops:** under 1–12 % of runtime sits below −45 dB (measured). A music bed or room tone runs underneath the whole video, ducked under the voice.
- **Pacing:** one short sentence per beat, about **2.1–2.2 words/second** (measured: 101 words in 46.5 s; 96 words in 45.6 s), with no dead air between sentences — the next card starts on the first syllable of the next line.
- **SFX:** soft whooshes on card entrances, a click on pills and cursors, nothing else.

---

## Structure templates

### A. Teaser (12–14 s, no VO)
1. 0–1 s — a red dot, a starburst, or one word on black.
2. 1–4 s — the claim, one line, cream background.
3. 4–9 s — 2–3 proof cards flying in, one line of support text each.
4. 9–12 s — keyword pill + cursor + "I'll send you the link".
5. 12–14 s — logo end card.

### B. Single argument (23–46 s, with VO)
Measured beat map of a 46.5 s reel:
- 0–6 s hook: "you're looking at this, and it wasn't made in After Effects" — black, one red dot, one card.
- 6–12 s proof: the tool's own UI, opened, with the same claim in a caption.
- 12–18 s mechanism: three cards in a row, each labelled with a red pill.
- 18–30 s problem: the objection, one line at a time, the accent marking the weak word.
- 30–40 s offer: price, struck-through price, what's included.
- 40–44 s CTA: keyword pill, comment bubble, "I'll DM you the link".
- 44–46.5 s end card, held.

### C. Full pitch (60–90 s, with VO)
1. Hook question, 3–5 s, dark.
2. Problem stated as a question the viewer has asked, 5–10 s, cream.
3. Mechanism: 4–6 beats, each a question + an icon/card ("who writes the script? who orders the shots? who moves the camera? who mixes the sound?").
4. The reveal: "this is where the skill comes in" — the file/skill card.
5. Live demo inside a laptop mockup: terminal typing, storyboard grid, chat bubbles with the client.
6. Offer: price, what's included, deadline.
7. CTA + end card.

---

## CTA and end card

- The CTA is always a **keyword pill**: `علّق` + the campaign word (`علّق: موشن` / `علق «موشن»` — the punctuation varies, the pill does not), with a comment icon and a cursor.
- Followed by one line: `ورح أبعثلك الرابط عالخاص.`
- The end card is the same in every video: logo mark, handle under it, keyword pill, on cream, held 1.3–3.0 s.

---

## Workflow

1. **Write the script first**, in the speaker's dialect, as beats: 4–10 words each. One beat = one card + one line.
2. **Record the voiceover first** and lock its timings. The edit is built to the audio, never the reverse.
3. **Storyboard the beats** in a table: beat #, line, card/prop, background, duration.
4. **Choose the background plan**: cream for reasoning, near-black for the hook and the offer, one hard swap per chapter.
5. **Build the renderer**: one scene component per beat, driven by a timeline; type, cards, motifs and cursor are all drawn in code (HTML/Canvas + headless capture, or Remotion).
6. **Render a 6 fps contact sheet** of the whole video and read it before watching: overlaps, text overflow and dead frames are obvious there.
7. **Fix, re-render, check the same beats again.**
8. **Mix**: VO first, bed under it, SFX last; peak below −1 dBFS, no clipping, no silence gaps.
9. **Export**: 1080×1920, 60 fps, H.264 High, `+faststart`, AAC 128 kbps — it must play on any phone.
10. **Run the checklist** below before delivering.

---

## Do

- Do keep one sentence per beat and one idea per video.
- Do keep the accent red for exactly three things: the keyword pill, the underlined word, the small marks.
- Do hold the end card long enough to be screenshotted.
- Do re-compose (not letterbox) for square and landscape cuts.
- Do render at 60 fps even when the movement is slow — the slow drift is what makes it look designed rather than animated.
- Do check Arabic shaping, ligatures and Latin-run direction on every beat.

## Don't

- Don't use more than one accent colour, or a second typeface "for variety".
- Don't add a transition between beats. A hard cut is the style.
- Don't put a person, a stock clip, or a photo of a screen in this format.
- Don't let a card, a badge or a mockup be bigger than the sentence it supports.
- Don't letter-space Arabic, don't use Arabic-Indic numerals when the source uses Western ones, don't let an Arabic line break mid-phrase.
- Don't invent a feature, a price, a deadline or a number that isn't true — this style's whole credibility is that the numbers are real.
- Don't copy the studied creator's logo, handle, product names or scripts into anything you publish.

---

## Pre-export checklist

- [ ] One claim, one keyword, one CTA — checkable from the first and last beat alone.
- [ ] Every text beat is spoken in the VO at the same moment; nothing on screen is unsaid.
- [ ] Palette: exactly one accent, background per section matches the plan.
- [ ] Headline occupies 6–9 % of frame height; nothing important above 12 % or below 88 %.
- [ ] Arabic: no letter-spacing, no broken phrase at a line break, diacritics off, Latin runs intact and LTR.
- [ ] No element overlaps another at any beat (checked on the 6 fps contact sheet).
- [ ] Cuts: 13–21 per minute, average shot 2.3–4.4 s, no dissolve anywhere.
- [ ] End card held ≥ 1.3 s, logo + handle + pill legible in a still.
- [ ] Audio: continuous bed, VO on top, no gap below −45 dB longer than a breath, no clipping.
- [ ] Export 1080×1920 / 60 fps / H.264 + faststart / AAC; plays on a phone before delivery.

---

## Variants you will meet on the same account

Two other formats show up in the same feed; they are **not** this style, but they borrow its palette and captions:

- **Raw handheld + stickers** (74–90 s): phone-shot screen recording in a dark room, floating emoji stickers and short Arabic captions in the accent colour. Use when the point is "look, it actually works" and authenticity beats polish.
- **Client brand explainer** (85 s): same grammar as this skill, brand colour instead of red, 3D avatars, word-by-word kinetic type on a white grid.

---

## Attribution

The look, the type scale, the palette and the pacing in this file were studied from 12 reels published by **@ihsanalapsi.dev** between 9 and 19 December 2026. This is an independent study for internal production use: the numbers are measured from his published videos, the method is written up from those measurements. His brand assets, product names and scripts are his — do not reuse them.
