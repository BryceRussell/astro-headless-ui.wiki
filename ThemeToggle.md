An advanced theme toggle button / theme managing script

The easiest way to use this component is in an element that is shared across all pages like a navbar or footer

> **Note**: This component contains advanced theme features like scoping and defining multiple themes, if your website only needs a light(default) and dark theme then try out the much simpler `<DarkThemeToggle>` component 

## Features

- Define what element gets themed
- Use multiple `<ThemeToggle>` together
- Scoped, theme more than one element on a page
- Persistent using `sessionStorage`
- Option to add system preference listener
- Ability to hide button and keep script for persistence
- Add `aria-label`, can override

## How to use

```jsx
---
import { ThemeToggle } from 'astro-headless-ui';
---

<ThemeToggle>Toggle Dark Theme</ThemeToggle>
<ThemeToggle theme="green">Toggle Green Theme</ThemeToggle>
<ThemeToggle theme="blue">Toggle Blue Theme</ThemeToggle>
```

**Output**:

```html
<script> ... </script>
<button onclick="bodydarkToggle()" aria-label="Toggle dark theme">
  Toggle Dark Theme
</button>

<script> ... </script>
<button onclick="bodygreenToggle()" aria-label="Toggle green theme">
  Toggle Green Theme
</button>

<script> ... </script>
<button onclick="bodyblueToggle()" aria-label="Toggle blue theme">
  Toggle Blue Theme
</button>
```

## Props

### `hide?: boolean`

Stops the button from rendering, but keeps the script. Useful for pages where the dark theme should persist without a toggle button on the page

### `...attrs`

**Type**: `HTMLAttributes<'button'>`

All other props passed to this component are passed as attributes to the toggle button (`id`, `class`, `style`, `aria-label`, `...`)

## Examples

### Persist theme without button

Add this to pages where the theme should persist without any visible toggle buttons

```jsx
<ThemeToggle hide />
```

### Using with `<ThemeIcon>`

```jsx
---
import { ThemeToggle, ThemeIcon } from 'astro-headless-ui';
import { Icon } from 'astro-icon';
---
<ThemeToggle style="padding:.5rem;">
  <ThemeIcon size="2rem"> 
    <Icon name="ri:sun-foggy-line"/>
    <Icon name="ri:moon-cloudy-line"/>
  </ThemeIcon>
</ThemeToggle>
```