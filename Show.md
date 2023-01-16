Acts like either a conditional or ternary statement, mostly used as conditional slot inside of a `<Switch>` component

## When do I Use This?

This is mostly used as a slot inside a `<Switch>` component, but it can also be used like a conditional or ternary render expression

## Props

### `when?: boolean`

**Default**: `false`

If `true` renders the `default` slot

if `false` renders the `false` slot

## Slots

`default`

Rendered if `when` prop is `true`

`false`

Rendered if `when` prop is `false`

## Examples

### Conditional

```jsx
<Show when={true}>
    <h1>Only Rendered if true</h1>
</Show>
```

### Ternary

Create a ternary by taking advantage of the `false` slot

```jsx
<Show when={true}>
    <h1>I am true</h1>
    <h1 slot='false'>I am false</h1>
</Show>
```

### Use inside <Switch>

```jsx
<Switch>
    <h3>This is a fallback</h3>
    <Show slot="1" when={false}>
        <h3>1 is True</h3>
    </Show>
    <Show slot="2" when={true}>
        <h3>2 is True</h3>
    </Show>
    <Show slot="3" when={true}>
        <h3>3 is True</h3>
    </Show>
</Switch>
```

**Output**

```html
<h3>2 is True</h3>
```