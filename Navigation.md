Create link navigation from a config object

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

**Types**:

```ts
interface ActiveProps extends HTMLAttributes<'a'> {
    text?: string;
}

interface LinkProps extends HTMLAttributes<'a'> {
    text?: string;
    active?: ActiveProps;
    mode?: 'join'|'spread'|'replace';
}

export interface Props {
    links: LinkProps[], // Array of Link objects to create navigation from
    defaults?: LinkProps,
    active?: ActiveProps, // Global active attributes (Applies to all elements)
    mode?: 'join'|'spread'|'replace';
}
```

### `links: LinkProps[]`

By default this prop takes an array of [`<Link>`](https://github.com/BryceRussell/astro-headless-ui/wiki/Link) prop objects, each object is spread onto a new [`<Link>`](https://github.com/BryceRussell/astro-headless-ui/wiki/Link) component

If customizing this component using slots this can be an array of anything, array items are passed as an argument to slot functions

### `defaults?: LinkProps`

Define a global prop object (avoid defining the same prop multiple times inside `links`)

Passes props to every object inside the `links` prop

### `active?: ActiveProps`

Define a global [`active`](https://github.com/BryceRussell/astro-headless-ui/wiki/Link#active-htmlattributesa) prop (avoid defining [`active`](https://github.com/BryceRussell/astro-headless-ui/wiki/Link#active-htmlattributesa) multiple times inside `links`)

Passed to all objects inside the `links` prop

### `mode?: 'join'|'spread'|'replace'`

Define a global [`mode`](https://github.com/BryceRussell/astro-headless-ui/wiki/Link#mode-joinspreadreplace) prop (avoid defining [`mode`](https://github.com/BryceRussell/astro-headless-ui/wiki/Link#mode-joinspreadreplace) multiple times inside `links`)

Passed to all objects inside the `links` prop

**Note**: The [`mode`](https://github.com/BryceRussell/astro-headless-ui/wiki/Link#mode-joinspreadreplace) prop defaults to `'join'`

## Slot Arguments

All slots have access to a `link` argument for defining rendering templates

Defining a rendering template using slots overrides the default [`<Link>`](https://github.com/BryceRussell/astro-headless-ui/wiki/Link) render

```tsx
<Navigation {...basicLinks}>
  {link => <li><a href={link.href} class={link.class}>{link.text}</a></li>}
</Navigation>
```

```ts
interface LinkProps extends HTMLAttributes<'a'> {
    text?: string;
    active?: ActiveProps;
    mode?: 'join'|'spread'|'replace';
}

interface ActiveProps extends HTMLAttributes<'a'> {
    text?: string;
}
```

## Slots

### `default`

Default rendering template for links

**Example**:

```ts
<Navigation {...basicLinks}>
  {link => <li><a href={link.href} class={link.class}>{link.text}</a></li>}
</Navigation>
```

### `active`

Rendering template for 'active' links only

**Example**:

```ts
<Navigation {...basicLinks}>
  {link => <li><a href={link.href} class={link.class}>{link.text}</a></li>}
  <active slot="active">
    {link => <li><a href={link.href} class:list={[link.class, link.active.class]}>{link.text}</a></li>}
  </active>
</Navigation>
```

