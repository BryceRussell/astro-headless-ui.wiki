Static flow component similar to [SolidJS `<Switch>`](https://www.solidjs.com/docs/latest/api#switchmatch), can also act like a [JavaScript switch statement](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/switch) using [`name`](https://github.com/BryceRussell/astro-headless-ui/wiki/Switch#name-string) prop and named slots

> **Note**: Designed to be used in combination with the [`<Show>`](https://github.com/BryceRussell/astro-headless-ui/wiki/Show) component, this it is not required when using [`name`](https://github.com/BryceRussell/astro-headless-ui/wiki/Switch#name-string) prop

## When do I Use This?

This component is useful when you want to do advanced conditional rendering

## How to use

There are two ways of using this switch component

```jsx
---
import { Switch, Show } from 'astro-headless-ui';
---
// Using numbered slots with `<Show>`
<Switch>
    <h1>Default is True</h1>
    <Show slot="1">
        <h1>1 is True</h1>
    </Show>
    <Show slot="2" when={true}>
        <h1>2 is True</h1>
    </Show>
    <Show slot="3">
        <h1>3 is True</h1>
    </Show>
</Switch>

// Using 'name' prop with named slots
<Switch name="two">
    <h1>Default is True</h1>
    <h1 slot="one">1 is True</h1>
    <h1 slot="two">2 is True</h1>
    <h1 slot="three">3 is True</h1>
</Switch>
```
**Output**
```html
<h1>2 is True</h1>
```

## Props

### `name?: string`

**[Example](https://github.com/BryceRussell/astro-headless-ui/wiki/Switch#using-name-prop-and-named-slots)**

Name of slot to render

[`<Show>`](https://github.com/BryceRussell/astro-headless-ui/wiki/Show) is not required when using this prop

### `default?: string`

**Default**: `'default'`

Default/fallback slot name

### `args: Record<string, any>`

**[Example](https://github.com/BryceRussell/astro-headless-ui/wiki/Switch#passing-arguments-to-slot-functions)**

Use this object to pass arguments to slot functions using slot names as a key and an argument as its value, requires [`name`](https://github.com/BryceRussell/astro-headless-ui/wiki/Switch#name-string) prop

### `key?: string`

**Default**: [`default`](https://github.com/BryceRussell/astro-headless-ui/wiki/Switch#default-string) prop

Key of default/fallback arguments when using [`args`](https://github.com/BryceRussell/astro-headless-ui/wiki/Switch#args-recordstring-any) prop

## Slot arguments

**[Example](https://github.com/BryceRussell/astro-headless-ui/wiki/Switch#passing-arguments-to-slot-functions)**

Slot arguments can be passed to any slot function using the [`name`](https://github.com/BryceRussell/astro-headless-ui/wiki/Switch#name-string) and [`args`](https://github.com/BryceRussell/astro-headless-ui/wiki/Switch#args-recordstring-any) props

## Slots

### [number]

**[Example](https://github.com/BryceRussell/astro-headless-ui/wiki/Switch#using-numbers-slots-and-)**

Expects the use of the [`<Show>`](https://github.com/BryceRussell/astro-headless-ui/wiki/Show) component ordered using numbered named slots by default. Slots are checked in order for content, the first slot that contains content will be rendered

### [name]

**Requires**: [`name`](https://github.com/BryceRussell/astro-headless-ui/wiki/Switch#name-string) prop

**[Example](https://github.com/BryceRussell/astro-headless-ui/wiki/Switch#using-name-prop-and-named-slots)**

Add a rendering option to your `<Switch>` using a named slot

## Examples

### Using numbers slots and [`<Show>`](https://github.com/BryceRussell/astro-headless-ui/wiki/Show)

```jsx
<Switch>
    <h1>Default is True</h1>
    <Show slot="1" when={false}>
        <h1>One is True</h1>
    </Show>
    <Show slot="2" when={true}>
        <h1>Two is True</h1>
    </Show>
    <Show slot="3" when={false}>
        <h1>Three is True</h1>
    </Show>
</Switch>
```
```html
<h1>Two is True</h1>
```

### Using [`name`](https://github.com/BryceRussell/astro-headless-ui/wiki/Switch#name-string) prop and named slots

This example will render a random slot every time it gets rendered

```jsx
<Switch name="Math.floor(Math.random() * 3)+''">
    <h1>Default is True</h1>
    <h1 slot="1">One is True</h1>
    <h1 slot="2">Two is True</h1>
    <h1 slot="3">Three is True</h1>
</Switch>
```

### Passing arguments to slot functions

You can pass argument to slots using the [`args`](https://github.com/BryceRussell/astro-headless-ui/wiki/Switch#args-recordstring-any) prop

```jsx
<Switch name="2" obj={{
    'default': 'Default',
    '1': 'One',
    '2': 'Two',
    '3': 'Three'
}}>
    {n => <h1>{n} is True</h1>}
    <one slot='1'>{n => <h1>{n} is True</h1>}</one>
    <two slot='2'>{n => <h1>{n} is True</h1>}</two>
    <three slot='3'>{n => <h1>{n} is True</h1>}</three>
</Switch>
```
```html
<h1>Two is True</h1>
```