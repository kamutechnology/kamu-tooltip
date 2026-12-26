# kamu-tooltip

A tooltip built as a Web Component, so it works the same in React, Vue, Angular, Astro, Next or plain HTML.

- Positions itself and stays inside the viewport (flips and shifts when there's no room).
- Opens on hover, focus or click, so it also works on touch screens.
- Accessible: linked with `aria-describedby`, closes with `Escape`, respects reduced motion.
- Themeable with CSS custom properties, no build step or config needed.

## Installation

```bash
npm install @kamutechnology/tooltip
# or
bun add @kamutechnology/tooltip
```

## Usage

Import the package once, anywhere in your app. That registers the `<kamu-tooltip>` element, which you can then use like any HTML tag.

```html
<script type="module">
  import '@kamutechnology/tooltip'
</script>

<kamu-tooltip>
  <a href="https://kamutechnology.com">Kamu Technology</a>
  <span slot="content">Get a quote</span>
</kamu-tooltip>
```

The first child is the trigger. The element with `slot="content"` is what the tooltip shows. Keep it short: screen readers read it as plain text when the trigger gets focus.

### Without a bundler

```html
<script type="module" src="https://esm.sh/@kamutechnology/tooltip"></script>
```

### Astro

Import it in a `<script>` tag. Astro bundles it and runs it in the browser.

```astro
<kamu-tooltip>
  <a href="https://kamutechnology.com">Kamu Technology</a>
  <span slot="content">Get a quote</span>
</kamu-tooltip>

<script>
  import '@kamutechnology/tooltip'
</script>
```

### React

React 19 supports custom elements directly.

```jsx
import '@kamutechnology/tooltip'

export function Credits() {
  return (
    <kamu-tooltip placement="bottom">
      <a href="https://kamutechnology.com">Kamu Technology</a>
      <span slot="content">Get a quote</span>
    </kamu-tooltip>
  )
}
```

With TypeScript, declare the element once so JSX accepts it:

```ts
// kamu-tooltip.d.ts
import type { KamuTooltip } from '@kamutechnology/tooltip'
import type { DetailedHTMLProps, HTMLAttributes } from 'react'

declare module 'react' {
  namespace JSX {
    interface IntrinsicElements {
      'kamu-tooltip': DetailedHTMLProps<HTMLAttributes<KamuTooltip>, KamuTooltip> &
        Partial<Pick<KamuTooltip, 'open' | 'placement' | 'trigger' | 'offset'>> & {
          'show-delay'?: number
          'hide-delay'?: number
        }
    }
  }
}
```

React 18 passes every prop as an attribute, so text and number attributes work but `open={false}` would still open it. Use `open` only on React 19, or control it through a ref (`ref.current.open = false`).

### Next.js

The element only exists in the browser, so load it from a client component:

```jsx
'use client'

import { useEffect } from 'react'

export function Credits() {
  useEffect(() => {
    import('@kamutechnology/tooltip')
  }, [])

  return (
    <kamu-tooltip>
      <a href="https://kamutechnology.com">Kamu Technology</a>
      <span slot="content">Get a quote</span>
    </kamu-tooltip>
  )
}
```

The server renders the tag as is and the tooltip starts working once the script loads. For TypeScript, use the declaration from the React section.

### Vue

Tell Vue that tags starting with `kamu-` are custom elements, so it doesn't try to resolve them as Vue components:

```js
// vite.config.js
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'

export default defineConfig({
  plugins: [
    vue({
      template: {
        compilerOptions: {
          isCustomElement: (tag) => tag.startsWith('kamu-'),
        },
      },
    }),
  ],
})
```

Then import it and use it in any template:

```vue
<script setup>
import '@kamutechnology/tooltip'
</script>

<template>
  <kamu-tooltip placement="bottom">
    <a href="https://kamutechnology.com">Kamu Technology</a>
    <span slot="content">Get a quote</span>
  </kamu-tooltip>
</template>
```

With Nuxt, set the same option under `vue.compilerOptions.isCustomElement` in `nuxt.config.ts` and import the package from a client-only plugin (`plugins/kamu-tooltip.client.ts`).

### Angular

Add `CUSTOM_ELEMENTS_SCHEMA` to the component that uses the tag:

```ts
import { Component, CUSTOM_ELEMENTS_SCHEMA } from '@angular/core'
import '@kamutechnology/tooltip'

@Component({
  selector: 'app-credits',
  schemas: [CUSTOM_ELEMENTS_SCHEMA],
  template: `
    <kamu-tooltip placement="bottom">
      <a href="https://kamutechnology.com">Kamu Technology</a>
      <span slot="content">Get a quote</span>
    </kamu-tooltip>
  `,
})
export class CreditsComponent {}
```

Properties can be bound as usual, for example `[open]="isOpen"` or `[showDelay]="300"`.

## API

### Attributes and properties

| Attribute    | Property    | Default         | Description |
| ------------ | ----------- | --------------- | ----------- |
| `open`       | `open`      | `false`         | Whether the tooltip is visible. Reflected, so it can be styled with `kamu-tooltip[open]`. |
| `placement`  | `placement` | `'top'`         | Preferred side: `top`, `right`, `bottom` or `left`, optionally with `-start` or `-end` (e.g. `bottom-start`). It flips to the other side when there's no room. |
| `trigger`    | `trigger`   | `'hover focus'` | Space-separated list of `hover`, `focus` and `click`. `manual` disables all of them so you control `open` yourself. |
| `show-delay` | `showDelay` | `0`             | Milliseconds before showing on hover. |
| `hide-delay` | `hideDelay` | `100`           | Milliseconds before hiding when the pointer leaves. Gives the pointer time to reach the tooltip. |
| `offset`     | `offset`    | `8`             | Distance from the trigger, in px. |

With `click` in `trigger`, a click pins the tooltip open until the next click on the trigger, a click outside or `Escape`. On touch screens, the first tap on a link shows the tooltip and the second one follows the link.

### Methods

| Method   | Description |
| -------- | ----------- |
| `show()` | Shows the tooltip right away. |
| `hide()` | Hides the tooltip right away. |

### Slots

| Slot      | Description |
| --------- | ----------- |
| (default) | The trigger. Use a focusable element, like a link or a button, so keyboard users can reach it. |
| `content` | The tooltip's content. |

### CSS custom properties

Set them on the element or on any ancestor. Setting them on a container applies them to every tooltip inside it.

| Property                      | Default          |
| ----------------------------- | ---------------- |
| `--kamu-tooltip-background`   | `#1f2937`        |
| `--kamu-tooltip-color`        | `#fff`           |
| `--kamu-tooltip-width`        | `max-content`    |
| `--kamu-tooltip-max-width`    | `16rem`          |
| `--kamu-tooltip-padding`      | `0.5rem 0.75rem` |
| `--kamu-tooltip-radius`       | `0.5rem`         |
| `--kamu-tooltip-shadow`       | `none`           |
| `--kamu-tooltip-font-size`    | `0.875rem`       |
| `--kamu-tooltip-line-height`  | `1.4`            |
| `--kamu-tooltip-text-align`   | `start`          |
| `--kamu-tooltip-arrow-size`   | `0.5rem`         |
| `--kamu-tooltip-arrow-radius` | `0`              |
| `--kamu-tooltip-duration`     | `150ms`          |
| `--kamu-tooltip-z-index`      | `1000`           |

```css
footer kamu-tooltip {
  --kamu-tooltip-background: #112033;
  --kamu-tooltip-color: #e8eef1;
  --kamu-tooltip-padding: 1rem;
  --kamu-tooltip-shadow: 0 20px 25px -5px rgb(0 0 0 / 0.4);
}
```

### CSS parts

For anything the custom properties don't cover:

| Part      | Description |
| --------- | ----------- |
| `tooltip` | The tooltip box. |
| `arrow`   | The arrow. It takes the tooltip's background. |

```css
kamu-tooltip::part(tooltip) {
  border: 1px solid #e5e7eb;
  font-family: Georgia, serif;
}
```

The slotted content is regular page markup, so it can be styled with your usual CSS or utility classes.

## Migrating from `@ctgcode/tooltip`

CTG Code is now Kamu Technology, and this package replaces `@ctgcode/tooltip`. It works the same; only the names change:

| Before                       | Now                          |
| ---------------------------- | ---------------------------- |
| `@ctgcode/tooltip`           | `@kamutechnology/tooltip`    |
| `<ctg-tooltip>`              | `<kamu-tooltip>`             |
| `--ctg-tooltip-*`            | `--kamu-tooltip-*`           |
| `CtgTooltip` (type)          | `KamuTooltip`                |

In Vue, update `isCustomElement` to match `kamu-` too.

## Development

```bash
bun install
bun run dev
```

`bun run dev` opens a demo page with every option. `bun run build` writes the package to `dist`.

## License

MIT
