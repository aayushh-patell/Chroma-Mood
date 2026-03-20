# Chroma Mood — Claude Code Build Instructions

## Project Overview

Build **Chroma Mood** — a single-page browser app that generates beautiful color palettes from mood words or phrases. The user types something evocative ("melancholy autumn", "3am diner", "first day of spring") and gets back a curated 5-color palette with hex codes, names, and usage suggestions. The vibe is Pinterest meets a high-end design tool — clean, minimal, tactile.

---

## Tech Stack

- **Single `index.html` file** — no build tools, no npm, no frameworks
- Vanilla HTML + CSS + JavaScript only
- **Anthropic API** via `fetch` to `https://api.anthropic.com/v1/messages`
- No backend, no server — runs entirely in the browser
- Fonts: Load **Inter** from Google Fonts

---

## API Integration

Call the Anthropic API directly from the browser:

```javascript
const response = await fetch("https://api.anthropic.com/v1/messages", {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
    "x-api-key": apiKey,
    "anthropic-version": "2023-06-01",
    "anthropic-dangerous-direct-browser-access": "true",
  },
  body: JSON.stringify({
    model: "claude-opus-4-5",
    max_tokens: 1024,
    messages: [
      {
        role: "user",
        content: PROMPT_HERE,
      },
    ],
  }),
});
```

**API Key handling:**

- On first load, if no key is stored, show a minimal overlay asking the user to paste their Anthropic API key
- Store the key in `localStorage` under `chroma_mood_api_key`
- Show a small subtle "Change API key" link in the footer

---

## Claude Prompt

Send this prompt to Claude with the user's mood phrase substituted in:

```
You are a color expert and designer. Given a mood phrase, generate a beautiful 5-color palette.

Mood phrase: "{USER_INPUT}"

Respond with ONLY a JSON array. No explanation, no markdown, no backticks. Just raw JSON.

[
  {
    "hex": "#hexcode",
    "name": "Evocative color name (2-4 words, poetic but not silly)",
    "role": "One of: Base, Accent, Highlight, Shadow, Neutral",
    "usage": "One short sentence on how to use this color in a design"
  }
]

Rules:
- Colors must be harmonious and feel cohesive as a palette
- Names should feel like they belong in a premium paint catalog (e.g. "Faded Linen", "Burnt Sienna Dusk")
- The palette should emotionally match the mood phrase
- Ensure good contrast variety — not all dark or all light
- Hex codes must be valid 6-character hex values
```

Parse the JSON response and render the palette.

---

## Layout & Visual Design

### Overall aesthetic

- **Pinterest / linear.app / are.na** vibes — lots of white space, subtle shadows, clean type
- Background: `#FAFAF9` (warm off-white, never pure white)
- Max content width: `720px`, centered
- All interactions feel smooth — use `transition: all 0.3s ease` throughout

### Page structure (top to bottom)

**1. Header**

- App name "Chroma Mood" in `Inter`, weight 600, ~28px, letter-spacing -0.5px
- Tagline below in muted gray: _"Type a feeling. Get a palette."_
- Subtle top border: 3px solid black (gives it a editorial feel)

**2. Input Area**

- Large single text input, placeholder: `"melancholy autumn..."`
- Input is wide (full content width), tall (~56px), large font (~18px), no visible border by default
- On focus: a clean bottom border appears (2px black), no box-shadow
- Generate button: solid black, white text, rounded-pill shape (`border-radius: 999px`)
- Button text: "Generate Palette" — on loading, text changes to a subtle animated "Generating..."
- Input and button sit on the same row on desktop, stack on mobile

**3. Palette Display**

- Shows after generation — animate in with a smooth `fadeInUp` (opacity 0→1, translateY 16px→0)
- **5 large color swatches in a row** (or 2-3 col grid on mobile)
- Each swatch card:
  - Top ~160px tall color block (the actual color, full width of card)
  - Bottom white section with:
    - Hex code in monospace font, medium weight
    - Color name in Inter, slightly larger, darker
    - Role badge (pill shape, light gray background)
    - Usage text in small muted gray
  - On hover: card lifts with `box-shadow: 0 8px 32px rgba(0,0,0,0.12)` and slight `translateY(-4px)`
  - Click the hex code → copies to clipboard → hex briefly shows "Copied!"

**4. Actions Bar** (below palette, only visible when palette exists)

- "Copy All Hex Codes" button — copies comma-separated hex values
- "Save Palette" button — saves to history (see below)
- "Regenerate" button — re-runs the same mood phrase for a different result
- Buttons are minimal: no fill, just a thin border and dark text

**5. Palette History**

- Below the actions bar, a section titled "Recent Palettes" with a subtle divider
- Shows up to 8 saved palettes in a compact grid
- Each saved item shows:
  - 5 tiny color dots in a row (12px circles)
  - The mood phrase in small text
  - A delete (×) button on hover
- Click a saved palette → loads it back into view
- History persists in `localStorage` under `chroma_mood_history`

**6. Footer**

- Minimal: just "Chroma Mood" + "Change API key" link, centered, very small text

---

## Interactions & States

| State          | Behavior                                                                 |
| -------------- | ------------------------------------------------------------------------ |
| Initial load   | Show header + input only. History shows if it exists.                    |
| Typing         | Nothing happens until submit                                             |
| Generating     | Button shows "Generating..." (pulsing opacity animation), input disabled |
| Success        | Palette fades in below input, actions bar appears                        |
| Error          | Small red error message below input ("Something went wrong. Try again.") |
| Clipboard copy | Hex code flashes "Copied!" in green for 1.5s                             |
| Empty input    | Button does nothing, input gets a brief shake animation                  |

---

## Typography

```css
font-family: "Inter", sans-serif;

/* Scale */
--text-xs: 11px;
--text-sm: 13px;
--text-base: 15px;
--text-lg: 18px;
--text-xl: 24px;
--text-2xl: 32px;

/* Weights */
--weight-normal: 400;
--weight-medium: 500;
--weight-semibold: 600;
```

---

## Color System (UI Chrome)

```css
--bg: #fafaf9;
--surface: #ffffff;
--border: #e8e8e5;
--text-primary: #1a1a1a;
--text-secondary: #6b6b6b;
--text-muted: #a0a0a0;
--accent: #000000;
--error: #d94f3d;
--success: #3d9e6b;
```

---

## Animations

```css
/* Fade in up — for palette reveal */
@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(16px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* Pulse — for generating state */
@keyframes pulse {
  0%,
  100% {
    opacity: 1;
  }
  50% {
    opacity: 0.5;
  }
}

/* Shake — for empty input */
@keyframes shake {
  0%,
  100% {
    transform: translateX(0);
  }
  25% {
    transform: translateX(-6px);
  }
  75% {
    transform: translateX(6px);
  }
}
```

---

## File Structure

Deliver a single file: `index.html`

Everything — HTML, CSS, JS — lives in this one file. Structure it as:

```
index.html
  <head>
    Google Fonts import (Inter)
    <style> ... all CSS ... </style>
  </head>
  <body>
    ... all HTML ...
    <script> ... all JS ... </script>
  </body>
```

---

## Quality Checklist

Before finishing, verify:

- [ ] Works on mobile (responsive, swatches stack to 2-col grid)
- [ ] API key persists across page reloads
- [ ] Palette history persists across reloads
- [ ] Clipboard copy works
- [ ] Empty input shows shake, not an error
- [ ] Error state shows clearly without breaking layout
- [ ] Generating state disables input + button
- [ ] No layout shift when palette appears
- [ ] All transitions feel smooth (nothing snaps)
- [ ] Palette names and hex codes are clearly legible on their swatch background
  - If a color is very dark, use white text; if very light, use dark text — detect via luminance

---

## Luminance-Based Text Color

Use this JS utility to determine whether to render text light or dark on each swatch:

```javascript
function getTextColor(hex) {
  const r = parseInt(hex.slice(1, 3), 16);
  const g = parseInt(hex.slice(3, 5), 16);
  const b = parseInt(hex.slice(5, 7), 16);
  const luminance = (0.299 * r + 0.587 * g + 0.114 * b) / 255;
  return luminance > 0.55 ? "#1A1A1A" : "#FFFFFF";
}
```

Apply this to the hex code, name, role badge, and usage text rendered on top of the color block.

---

## Example Mood Phrases (for testing)

- `melancholy autumn`
- `3am diner`
- `first snow of the year`
- `sunburnt nostalgia`
- `deep ocean silence`
- `golden hour on a rooftop`
- `vintage record store`
- `anxious sunday evening`
