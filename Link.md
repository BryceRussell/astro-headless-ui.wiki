An anchor `a` element that changes when active (`href` matches `Astro.url.pathname`)

**Features**:

- Add text to link using prop
- Pass attributes if active
- Define an alternative render if link is active using the `active` slot

**Example**:

```tsx
---
import { Link } from 'astro-headless-ui';
---
<Link href="/" class="link" active={{class: "active"}}>Home</Link>
```

**Output**:

```html
// Default
<a href="/" class="link">Home</a>

//Active
<a href="/" class="link active">Home</a>
```


## Props

### `active?: Props`

An object of props passed to the link when it is active

### `text?: string`

Adds text inside your link, useful for controlling text when link is active

### `...attrs`

**Type**: `HTMLAttributes<'a'>`

All other props are spread onto the link element as attributes

## Slots

### `default`

Slot text/elements between your link

**Example**:

```tsx
<Link href="/">Home</link>
```

**Output**:
```html
<a href="/">Home</a>
```

### `active`

This slot replaces the link entirely with itself if the link is active

**Example**:

```tsx
<Link href="/" class="link">
  Home
  <a slot="active" href="/" class="link active">Home</a>
</Link>
```
**Output**:
```html
// Default
<a href="/" class="link">Home</a>

//Active
<a href="/" class="link active">Home</a>
```