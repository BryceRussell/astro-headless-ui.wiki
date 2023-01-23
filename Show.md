Acts like a conditional or ternary statement, mostly used as conditional child slot inside of a [`<Switch>`](https://github.com/BryceRussell/astro-headless-ui/wiki/Switch) component

## When do I Use This?

This component is mostly used as a child slot inside of a [`<Switch>`](https://github.com/BryceRussell/astro-headless-ui/wiki/Switch) component, but it can also be used like a conditional or ternary expression

## How to Use

```jsx
---
import { Show } from 'astro-headless-ui';
---
<Show when={true}>
    <h1>I am True</h1>
</Show>
```
```html
<h1>I am True</h1>
```

**[More Examples](#examples)**

## Props

### `when?: boolean`

**Default**: `false`

If `true` renders the `default` slot

if `false` renders the `false` slot

## Slots

### `default`

Rendered if `when` prop is `true`

### `false`

Rendered if `when` prop is `false`

## Examples

### Conditional

```jsx
<Show when={true}>
    <h1>I am True</h1>
</Show>
```
```html
<h1>I am True</h1>
```

### Ternary

Create a ternary by taking advantage of the `false` slot

```jsx
<Show when={false}>
    <h1>I am true</h1>
    <h1 slot='false'>I am false</h1>
</Show>
```
```html
<h1>I am false</h1>
```

### Use inside a [`<Switch>`](https://github.com/BryceRussell/astro-headless-ui/wiki/Switch)

```jsx
<Switch>
    <h3>This is a fallback</h3>
    <Show slot="1" when={false}>
        <h1>1 is True</h1>
    </Show>
    <Show slot="2" when={true}>
        <h1>2 is True</h1>
    </Show>
    <Show slot="3" when={true}>
        <h1>3 is True</h1>
    </Show>
</Switch>
```
```html
<h1>2 is True</h1>
```