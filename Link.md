An anchor `a` element that changes when active (`href` matches `Astro.url.pathname`)

**Features**:

- Add text to link using prop
- Pass attributes if active
- Define an alternative render if link is active using the `active` slot
- **New**: Added `mode` prop to control how active attributes are passed to a link

**Example**:

```tsx
---
import { Link } from 'astro-headless-ui';
---
<Link href="/" class="link" active={{class: " active"}}>Home</Link>
```

**Output**:

```html
// Default
<a href="/" class="link">Home</a>

//Active
<a href="/" class="link active">Home</a>
```


## Props

### `active?: HTMLAttributes<'a'>`

Attributes passed to link when active

You can also pass a `text` key inside `active` to interact with a links text when active
```ts
interface Active extends HTMLAttributes<'a'> {
  text?: string;
}
```

### `mode?: 'join'|'spread'|'replace'`

**Default**: `join`

Controls how the `active` prop is passed/added to a link when active

`join`: Join default and active attributes together (`default[key] += active[key]`), the `text` key will be replaced instead of joined

`spread`: Spread the active attributes over default attributes (`{...default, ...active}`)

`replace`: Only pass `active` attributes, all other attributes are ignored

### `text?: string`

Add text to your link, useful for controlling the text of a link when active/inactive

### `...attrs?: HTMLAttributes<'a'>`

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