An advanced multi theme toggle button / theme management script

The easiest way to use this component is in another component that is shared across all pages like a layout, navbar, footer, etc

> **Note**: If your website only needs a light(default) and dark theme then try out the much smaller and simpler [`<DarkThemeToggle>`](/BryceRussell/astro-headless-ui/wiki/DarkThemeToggle) component

### When should I use this?

This component is used when you want more than two themes (light/dark), it allows you to define as many theme options for an element as you want and even have multiple themed elements per page

## Features

- Define what element gets themed
- Use multiple `<ThemeToggle>` together
- Scoped, theme more than one element on a page
- Persistent using `sessionStorage`
- Option to add system preference listener
- Ability to hide button and keep script for persistence
- Automatically add and `aria-label`, can override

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

### `selector?: string`

**Default**: `body`

A `document.querySelector()` string used to select what element the `theme` is added to, if undefined script defaults to `document.body`

### `scope?: string`

**Default**: `hashId(selector)`

Only used in advanced cases, recommended to use default

This prop is used to group themes together, all `<ThemeToggle>`s that share the same `selector` must also share the same `scope`. This value is used to create `sessionStorage` keys and declare toggle functions, only suggested to change if you want control over key/function names

### `theme?: string`

**Default**: `dark`

The name of the theme, added as a class to `selector`, this should be a one word lowercase string without any special characters

### `dark?: boolean`

**Default**: `false`

If true, attaches theme to event listener for system theme preference changes. Adds `theme` as class if dark mode is true, removes all theme classes from the `selector` if dark mode is false (light mode). Can only be used on one `<ThemeToggle>` per `selector`

### `hide?: boolean`

**Default**: `false`

Stops the button from rendering, but keeps the script. Useful for pages where the dark theme should persist without a toggle button on the page

### `...attrs`

**Type**: `HTMLAttributes<'button'>`

**Default**: ```js
{
  onclick: `${scope}${theme}()`,
  'aria-label': `Toggle ${theme} theme`,
}
```

All other props passed to this component are passed as attributes to the toggle button (`id`, `class`, `style`, `aria-label`, `...`)

## Examples

### Persist themes without button

Add this to pages where the theme should persist without any visible toggle buttons

```jsx
<ThemeToggle hide />
```

### Listen to system theme preference changes

Use the `dark` prop on a theme to for it to detect dark theme preference, can only be used on one `<ThemeToggle>` per `selector`

```jsx
<ThemeToggle dark>This theme will toggle if prefers-color-scheme is dark</ThemeToggle>
<ThemeToggle theme="blue">This theme will only toggle if this button is clicked</ThemeToggle>
```

### Scope themes using selector

Themes can be added to any element on the page using the `selector` prop, this example adds 4 theme options to only the footer
 
```jsx
<ThemeToggle selector="footer">Toggle Dark Footer Theme</ThemeToggle>
<ThemeToggle selector="footer" theme="blue" dark>Toggle Blue Footer Theme</ThemeToggle>
<ThemeToggle selector="footer" theme="green">Toggle Green Footer Theme</ThemeToggle>
<ThemeToggle selector="footer" theme="red">Toggle Red Footer Theme</ThemeToggle>
```

### Using with `<IconSwitch>`

```jsx
---
import { ThemeToggle, IconSwitch } from 'astro-headless-ui';
import { Icon } from 'astro-icon';
---
<ThemeToggle style="padding:.5rem;">
  <IconSwitch size="2rem"> 
    <Icon name="ri:sun-foggy-line"/>
    <Icon name="ri:moon-cloudy-line"/>
  </IconSwitch>
</ThemeToggle>
```