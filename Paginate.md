This is the SSR component version of Astro's SSG [`paginate()`](https://docs.astro.build/en/reference/api-reference/#paginate) method

**Note**: Paginating an index requires a rest route ([`[...page].astro`](https://docs.astro.build/en/core-concepts/routing/#rest-parameters))

**Features**:

- Paginate an array of data
- Target a specific page using the page number as a named slot
- Compatible with `<Pagination>` component for page navigation

**Example**:

```tsx
---
import { Paginate } from 'astro-headless-ui';

const posts = await fetch('https://jsonplaceholder.typicode.com/posts').then(response => response.json())
---

<Paginate page={Astro.params.page} data={posts}>
    {page => (
        <section>
            { page.data.map(post => (
                <article>
                    <h2>{post.title}</h2>
                    <p>{post.body}</p>
                </article>
            ))}
        </section>
    )}
</Paginate>
```

## Props

### `data`

**Type**: `any[]`

Array of data to split into pages

### `size`

**Type**: `string | number`

**Default**: `10`

Number of items assigned to a page

### `page`

**Type**: `string | number`

**Default**: `1`

Number of page to display/render, designed to be used in SSR with `Astro.params`

**Note**: Paginating an index requires a rest route ([`[...page].astro`](https://docs.astro.build/en/core-concepts/routing/#rest-parameters))

**Example**:

```jsx
// src/pages/[...page].astro
<Paginate page={Astro.params.page}>
    ...
</Paginate>
```

## Slots

### `default`

Default for render for page

```jsx
<Paginate>
    {page => (
      ...
    )}
</Paginate>
```

### `[number]`

Target a specific page for an alternative render using the page number as a named slot

In this example the first page of the pagination is completely replaced with a single element `<h1>First Page</h1>`

```jsx
<Paginate>
    <first slot="1">{() => <h1>First Page</h1>}</first>
    {page => (
      ...
    )}
</Paginate>
```

## Slot Arguments

All slots are passed a `page` argument

```ts
interface Page {
    data: any[]; // Array of data for the current page
    start: number; // Index of first item on current page
    end: number; // Index of last item on current page
    size: number; // How many items per-page
    total: number; // The total number of items across all pages
    current: number; // The current page number, starting with 1
    last: number; // The total number of pages
}
```

```tsx
<Paginate>
    {page => (
        ...
    )}
</Paginate>
```

## Examples

### Adding Navigation with Pagination

Easily add page navigation to your page using the `<Pagination>` component

```tsx
---
const posts = await fetch('https://jsonplaceholder.typicode.com/posts')
    .then(response => response.json())
---
<Paginate data={posts} size="10" page={Astro.params.page}>
    { page => (
        <section>
            { page.data.map(post => (
                <article>
                    <h2>{post.id} - {post.title}</h2>
                    <p>{post.body}</p>
                </article>
            ))}
        </section>
        <nav>
            <Pagination url="/posts" total={page.last} current={page.current}>
                <active slot="active">{page => <span>{page.number}</span>}</active>
                <span slot="disabled">...</span>
                {page => <a href={page.href}>{page.number}</a>}
            </Pagination>
        </nav>
    )}
</Paginate>
```