# getkan-css

A simple collection of css reset and tailwind configs for quickly styling new projects.

Tailwind CSS v4 theme, base styles and small component classes extracted from
the styling that repeats across getkan projects
([miss-micros-magick-wheel](https://github.com/getkan/miss-micros-magick-wheel),
[m-m-m-w](https://github.com/getkan/m-m-m-w),
[MysticTypeWriter](https://github.com/getkan/MysticTypeWriter)): a near-black
background, a darker "screen" surface, off-white text and borders, slate
highlights, a monospace-led type stack, and rounded 2px-outlined panels.

## Use

```sh
npm i tailwindcss getkan-css      # or: npm i github:getkan/getkan-css
```

```css
/* app.css — pulls in tailwindcss itself, so do not import it again */
@import "getkan-css";
```

Or pick parts: `getkan-css/theme.css` (tokens only), `getkan-css/base.css`,
`getkan-css/components.css`. These must be imported after `@import "tailwindcss"`.

## Tokens

| Utility color | Dark (default) | Light | Role |
| --- | --- | --- | --- |
| `background` | `#0b0e14` | `#f5f5f5` | Page background |
| `screen` | `#050a0f` | `#ffffff` | Panel / input surface |
| `offwhite` | `#f5f5f5` | `#0b0e14` | Primary text and borders |
| `highlight-dark` | `#1f2937` | `#d1d5db` | Hover fill, dividers |
| `highlight-light` | `#9ca3af` | `#4b5563` | Muted text |
| `danger` / `success` / `warning` | red / green / amber | darker variants | Status |

The original five names are unchanged, so existing classes keep working; they
resolve through `--gk-*` variables so the light palette flips them (so
`offwhite` is dark text in light mode). Light mode follows
`prefers-color-scheme`; force a theme with `<html data-theme="light|dark">`.

Fonts: `font-mono` (and `font-sans`) is `"SF Mono Regular"` with fallbacks to
`ui-monospace`, Menlo, Consolas, so it renders well off the author's machine.
Animations: `animate-blink`, `animate-scroll`, `animate-fall` (the last two
from the keyframes in the source repos).

## Base

Box-sizing, antialiased monospace text, themed body, themed `::selection`,
visible `:focus-visible` outlines, pointer cursors for buttons, and a global
`prefers-reduced-motion` reset.

## Components

| Class | Replaces the repeated utilities |
| --- | --- |
| `panel` | `border-offwhite bg-screen relative flex flex-col gap-4 rounded-lg border-2 p-8` |
| `panel-title` | the floating `absolute -top-4 left-2 … rounded-4xl px-4 font-bold` label |
| `btn`, `btn-danger` | `border-offwhite bg-background hover:bg-highlight-dark … rounded-lg border-2 p-2 font-bold` |
| `field`, `label`, `input`, `hint` | form controls (`aria-invalid="true"` styles errors) |
| `row`, `row-meta` | `border-highlight-dark flex flex-wrap gap-x-3 border-b-2 pb-2 text-lg` + muted `tabular-nums` meta |
| `badge`, `link`, `alert`, `alert-danger`, `alert-success` | small additions |

```html
<section class="panel">
  <h2 class="panel-title">Reading</h2>
  <div class="row"><span class="font-bold">Title</span><span class="row-meta ml-auto">2026-01-01</span></div>
  <button class="btn">Save</button>
</section>
```

## Develop

`npm run build:check` compiles `test/entry.css` with the Tailwind CLI to verify
the stylesheet builds.
