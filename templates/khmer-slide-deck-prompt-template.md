# Reusable Prompt Template — Khmer Classroom Slide Deck Generator

Paste everything below, then replace the `{{ }}` placeholders at the bottom with your lesson title + content. This reproduces the exact style/system used in the "តោះមកចែក!" (division) slide deck.

---

## MASTER PROMPT (copy from here down)

Build a **single self-contained HTML file** (no external files, no build step, no internet-dependent assets) that is an animated, projector-friendly Khmer-language classroom slide deck for primary school (Grade 3–6). Follow this exact design system and structure:

### 1. Tech constraints
- One `.html` file: inline `<style>` and inline `<script>`, vanilla JS only (no frameworks, no CDN links).
- Must run fully offline in a browser/projector with no internet connection.
- All visuals are either **pure CSS/SVG shapes** (for diagrams, manipulatives, illustrations) or **standard emoji** — never real photos or external image URLs. Reason: guarantees the file works with zero connectivity.
- Khmer text throughout (`lang="km"`), using font stack: `'Khmer OS Siemreap','Leelawadee UI','Khmer OS','Noto Sans Khmer',sans-serif` for body text, and `'Khmer OS Muol Light','Khmer OS Muol','Leelawadee UI','Noto Sans Khmer',sans-serif` for display/headline text (apply via a `.display` class).
- Use Khmer numerals (១២៣...) in on-slide content, not Arabic numerals, unless showing a formula/equation where digits are clearer.

### 2. Design tokens (CSS variables in `:root`)
```
--bg:#F8FAFC;
--blob-yellow:#FDF3C8;
--blob-blue:#DCEEFB;
--ink:#2D3748;          /* headings */
--body:#4A5568;         /* body text */
--accent-blue:#4FB8E8;
--accent-blue-dark:#2E93C4;
--accent-yellow:#F2C94C;
--accent-green:#7FBA5B;
--card-shadow: 0 6px 18px rgba(45,55,72,.08);
--white:#FFFFFF;
```
Keep this exact palette so all decks feel like one family/brand.

### 3. Page chrome (present on every deck)
- Full-viewport `.app` container (`width:100vw; height:100vh; overflow:hidden`).
- Two decorative soft-color background "blobs" (absolute-positioned circles, one yellow top-right, one organic-blob-shaped blue bottom-left), `pointer-events:none`, sitting behind content (`z-index:0`).
- A `.slides-wrapper` holding all `<section class="slide">` elements stacked with `position:absolute; inset:0`, each starting `opacity:0; pointer-events:none; transform:translateX(30px)`, and the active one gets `.active` (opacity 1, translateX 0). A `.leaving` class handles the exit animation (translateX -30px). Transition: `opacity .45s ease, transform .45s ease`.
- Bottom nav bar: a `◀` prev button, a row of clickable dots (one per slide, `.active` dot highlighted), and a `▶` next button. Buttons are circular, accent-blue, with a small drop "3D" shadow (`box-shadow:0 3px 0 var(--accent-blue-dark)`) and a pressed state on `:active`.
- Keyboard support: ArrowLeft/ArrowRight navigate slides.
- Disable prev button on first slide, next button on last slide.

### 4. Entrance micro-animations (staggered, JS-driven)
- Any `.card` elements on the active slide: on slide-enter, remove then re-add a `.show` class per card with an increasing `setTimeout` delay (~120ms base + 150ms stagger per card), animating from `opacity:0; translateY(16px)` to `opacity:1; translateY(0)` over `.5s ease`.
- Any `.check-list .item` elements: same staggered reveal pattern but sliding in from the right (`translateX(14px)` → `translateX(0)`), ~150ms base + 250ms stagger.
- Re-trigger these animations every time `goTo(idx)` runs (call a `playEntranceAnimations(idx)` function after switching the active slide).

### 5. Slide-type library
Compose the deck from these reusable slide templates (mix and match based on lesson content — a typical deck uses 10–14 slides):

1. **Cover slide** — centered icon badge (big circle, relevant emoji), `.display` H1 title, bold accent-colored subtitle line describing the specific sub-topic.
2. **Definition slide** — centered, `.display` H2 question/heading, short green "eyebrow" divider bar under it, then one large centered sentence defining the concept in simple words, with the key term(s) bolded in `--ink` color.
3. **Key-terms grid** — H2 with a small blue "kicker bar" beside it, followed by a `.card-grid` of 3 equal white cards (rounded corners, soft shadow, colored bottom border in blue/yellow/green rotation), each with a circular icon badge + short heading + one-sentence explanation.
4. **Worked example (manipulatives/illustration) slide** — two-column `.example-body`: text column with short explanatory lines and a bolded "dashed-box" showing the equation being solved; visual column is a light-colored bordered panel containing simple CSS-built manipulatives (e.g., base-ten blocks: a small unit square, a tall "rod" made of repeating unit stripes, a "flat" 2D grid square, and a pseudo-3D "cube" built from 3 skewed divs) or other subject-appropriate CSS diagrams — never photos.
5. **"Think it through" slide** — two columns: a yellow box posing a guiding question (e.g., an inverse-operation prompt) with the key equation in a white dashed-border pill, plus a right-hand staggered checklist (green checkmark bullets) reinforcing the reasoning in 2–3 short sentences.
6. **Big reveal slide** — centered: small heading ("The answer is..."), then a huge accent-blue number/answer in display font, a supporting equation line underneath, and one short reinforcing sentence.
7. **Transition/section-break slide** — centered icon badge (green), `.display` heading announcing the next section (e.g. "Practice Problems"), green eyebrow bar, one short setup sentence.
8. **Word-problem slide** — two-column: a bordered white box with the story problem text (character/quantity bolded) and the question, paired with a circular "illustration" panel (soft gradient background, one large emoji) representing the problem's subject.
9. **Step-by-step solve slide** — a 3-card `.card-grid` (blue/yellow/green accent rotation) labeled Step 1 / Step 2 / Step 3, each showing: what to write, what to think, and the final answer — mirroring how a teacher would narrate solving it aloud.
10. **"It's everywhere" real-world relevance slide** — 3-card grid of everyday contexts where the concept applies (yellow icon badges), one card optionally containing a bonus mini practice equation.
11. **Closing/encouragement slide** — centered, big `.display` congratulations heading, a follow-up question prompt, one line encouraging independent practice, and a short cheerful sign-off line in green.
12. **Image/illustration sources slide (always include as the last slide)** — a note box stating that all visuals were custom-built with CSS/SVG or are standard emoji (no external images), specifically so the file works fully offline with no internet connection, followed by a short list/row per visual type used (icon swatch + one-line description of what it represents).

### 6. Layout & responsiveness rules
- Use `vw`/`vh` units for font sizes and spacing so the deck scales to any screen/projector.
- Titles ~2.4–2.6vw, body/card text ~1.15–1.5vw, cover title ~4.4vw, big reveal number ~9vw.
- Include a `@media (max-width:700px)` block that stacks any multi-column `.example-body/.think-body/.wp-body/.card-grid` into a single column and scales up font sizes for small/mobile screens.
- Cards and panels always use soft rounded corners, a subtle shadow, and a colored accent (border, badge background) drawn from the palette — never flat/plain white with no accent.

### 7. JS behavior spec
- Track `current` slide index; `goTo(idx)` guards against out-of-range/duplicate calls, toggles `.active`/`.leaving` classes with a ~460ms cleanup timeout, updates the dots, updates disabled state of prev/next, and calls `playEntranceAnimations`.
- Build the dot navigation dynamically from a `TOTAL_SLIDES` count rather than hardcoding each dot.

---

## HOW TO USE THIS TEMPLATE
When requesting a new deck, just give:
1. **Lesson title** (Khmer), e.g. "ការគុណលេខ ២ខ្ទង់" (2-digit multiplication)
2. **Grade level**
3. **Key content**: the definition, 1–2 worked examples with numbers, 1–2 word problems, and any real-world contexts you want included.

### Fill-in request format:
```
Using the slide-deck style/system above, generate a full HTML lesson deck for:

Lesson title: {{ lesson title in Khmer }}
Grade level: {{ grade }}
Core concept to define: {{ 1-sentence definition/concept }}
Worked example 1: {{ equation/numbers }}
Worked example 2 (harder/regrouping case, if relevant): {{ equation/numbers }}
Word problem: {{ short story problem }}
Real-world contexts (2-3): {{ list }}
Any extra notes: {{ e.g. specific manipulative to illustrate, tone, slide count }}
```

---

*Saved for reuse — just paste the Master Prompt section plus your filled-in request each time you need a new lesson deck in this exact visual/animation style.*
