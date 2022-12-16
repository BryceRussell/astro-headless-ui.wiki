Create link a list of links using JS objects, useful for configuration files and more

## Features

- Create a list of links using a JS object
- Pass attributes if link is 'active'
- 3 different ways to add active attributes (join, spread, replace) 
- Define default attributes applied to all links
- Use slots functions as render templates for links
- Define alternative render for active link using 'active' named slot

## When do I use this?

This component is useful when using a config to control navigation on your website, though it has many helpful features that make it useful any time there is a list of links on your site

**Example**: 

```tsx
---
import { Navigation } from 'astro-headless-ui';

const links = {
    active: { class: ' active' }, 
    defaults: { class: 'link' },
    links: [
        {
            text: 'Home',
            href: '/'
        },
        {
            text: 'Services',
            href: '/services'
        },
        {
            text: 'About Us',
            href: '/about-us'
        }
    ]
}
---

<nav>
  <Navigation {...links}/>
</nav>
```

**Output**:

```tsx
<nav>
  <a class="link active" href="/">Home</a>
  <a class="link" href="/services">Services</a>
  <a class="link" href="/about-us">About Us</a>  
</nav>
```

## Props

### `links: Link[]`

```tsx
interface Link extends HTMLAttributes<'a'> {
    text?: string;
    active?: Active;
    mode?: 'join'|'spread'|'replace';
}
```

By default this prop takes an array of [`<Link>`](https://github.com/BryceRussell/astro-headless-ui/wiki/Link) prop objects, each object is spread onto a new [`<Link>`](https://github.com/BryceRussell/astro-headless-ui/wiki/Link) component

If customizing this component using slots this can be an array of anything, array items are passed as an argument to slot functions

### `defaults?: Link`

```tsx
interface Link extends HTMLAttributes<'a'> {
    text?: string;
    active?: Active;
    mode?: 'join'|'spread'|'replace';
}
```

Define default attributes that are spread onto to all links

Helps to avoid attribute repetition in the `links` prop

### `active?: Active`

```ts
interface Active extends HTMLAttributes<'a'> {
    text?: string;
}
```

Define an [`active`](https://github.com/BryceRussell/astro-headless-ui/wiki/Link#active-htmlattributesa) prop object for all links

All attributes in this object will be passed to a link if 'active', `mode` prop controls how attributes are added

### `mode?: 'join'|'spread'|'replace'`

**Default**: `join`

Define a default [`mode`](https://github.com/BryceRussell/astro-headless-ui/wiki/Link#mode-joinspreadreplace) prop for all links

Controls how 'active' object is added to links

## Slot Arguments

All slots have access to a `link` argument for defining rendering templates

Defining a rendering template using slots overrides the default [`<Link>`](https://github.com/BryceRussell/astro-headless-ui/wiki/Link) render


```ts
interface Link extends HTMLAttributes<'a'> {
    text?: string;
    active?: Active;
    mode?: 'join'|'spread'|'replace';
}

interface Active extends HTMLAttributes<'a'> {
    text?: string;
}
```

```tsx
<Navigation {...links}>
  {link => <li><a href={link.href} class={link.class}>{link.text}</a></li>}
</Navigation>
```

## Slots

### `default`

Default rendering template for all links

**Example**:

```ts
<Navigation {...links}>
  {link => <li><a href={link.href} class={link.class}>{link.text}</a></li>}
</Navigation>
```

### `active`

Rendering template for 'active' links only

**Example**:

```ts
<Navigation {...links}>
  <a slot="active">This is an active link</a>
</Navigation>
```

