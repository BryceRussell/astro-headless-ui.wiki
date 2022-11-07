An anchor `a` element that changes when active (`href` matches `Astro.url.pathname`)

**Features**:

- Add text to link using prop
- Change element's attributes if active
- Define an alternative render if link is active using the `active` slot

**Example**:

```tsx
---
import { Link } from 'astro-headless-ui';
---
<Link href="/" active={{style:"color:red;"}}>Home</Link>

{/* or */}

<Link href="/">
  Home
  <a slot="active" href="/" style="color:red;">Home</a>
</Link>
```

**Output**:

```html
// Default
<a href="/">Home</a>

//Active
<a href="/" style="color:red;">Home</a>
```


## Props

### `active?: HTMLAttributes<'a'>`

Attributes to spread onto element if link is active

**Example**:

```tsx
<Link href="/" class="link" active={{class: "link active"}}>Home</Link>
```

### `replace?: boolean`

If true, only spreads the `active` attributes to the link (Replace current attributes entirely)

If false (default), spread active attributes over the links current attributes

### `text?: string`

Add text to your link

### `...attrs?: HTMLAttributes<'a'>`

All other props are spread onto the link element as attributes

## Slots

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