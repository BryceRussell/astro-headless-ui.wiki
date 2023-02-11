Static flow component similar to [SolidJS `<Switch>`](https://www.solidjs.com/docs/latest/api#switchmatch), can also act similar to a [JavaScript switch statement](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/switch) using [`name`](https://github.com/BryceRussell/astro-headless-ui/wiki/Switch#name-string) prop

> **Note**: Designed to be used with the [`<When>`](https://github.com/BryceRussell/astro-headless-ui/wiki/When) component, this it is not required when using [`name`](https://github.com/BryceRussell/astro-headless-ui/wiki/Switch#name-string) prop

## When do I Use This?

This component is useful when you want to do advanced conditional rendering

## How to use

There are two ways of using this switch component

```jsx
---
import { Switch, When } from 'astro-headless-ui';
---
// Using with `<When>`
<Switch>
    <h1>Default is True</h1>
    <When slot="1">
        <h1>1 is True</h1>
    </When>
    <When slot="2" when={true}>
        <h1>2 is True</h1>
    </When>
    <When slot="3">
        <h1>3 is True</h1>
    </When>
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

A named slot, lets you choose what slot gets rendered, if no slot if passed the [`default`](https://github.com/BryceRussell/astro-headless-ui/wiki/Switch#slots-default) slot is rendered

[`<When>`](https://github.com/BryceRussell/astro-headless-ui/wiki/When) is not required when using this prop

### `default?: string`

**Default**: `'default'`

Default/fallback slot name

### `args: Record<string, any>`

**[Example](https://github.com/BryceRussell/astro-headless-ui/wiki/Switch#passing-arguments-to-slot-functions)**

An object that passes arguments to slot functions, use slot names as a key with an argument as its value, requires [`name`](https://github.com/BryceRussell/astro-headless-ui/wiki/Switch#name-string)

### `arg?: string`

**Default**: value of [`default`](https://github.com/BryceRussell/astro-headless-ui/wiki/Switch#default-string) prop

Key to default/fallback argument when using [`args`](https://github.com/BryceRussell/astro-headless-ui/wiki/Switch#args-recordstring-any) prop

## Slot arguments

**[Example](https://github.com/BryceRussell/astro-headless-ui/wiki/Switch#passing-arguments-to-slot-functions)**

Slot arguments can be passed to any slot function using the [`name`](https://github.com/BryceRussell/astro-headless-ui/wiki/Switch#name-string) and [`args`](https://github.com/BryceRussell/astro-headless-ui/wiki/Switch#args-recordstring-any) props

## Slots

### `default`

Fallback slot 

### `[name]`

Expects a [`<When>`](https://github.com/BryceRussell/astro-headless-ui/wiki/When) component with a named slot by default, the name does not matter. Slots are checked in order for content, the first slot that contains content will be rendered

**[Example](https://github.com/BryceRussell/astro-headless-ui/wiki/Switch#using-numbers-slots-and-)**

#### Using `name` prop

You can also use the [`name`](https://github.com/BryceRussell/astro-headless-ui/wiki/Switch#name-string) prop to control which slot gets rendered

**[Example](https://github.com/BryceRussell/astro-headless-ui/wiki/Switch#using-name-prop-and-named-slots)**

## Examples

### Using numbers slots and [`<When>`](https://github.com/BryceRussell/astro-headless-ui/wiki/When)

```jsx
<Switch>
    <h1>Default is True</h1>
    <When slot="1" when={false}>
        <h1>One is True</h1>
    </When>
    <When slot="2" when={true}>
        <h1>Two is True</h1>
    </When>
    <When slot="3" when={false}>
        <h1>Three is True</h1>
    </When>
</Switch>
```
```html
<h1>Two is True</h1>
```

### Using Frontmatter Variables

```jsx
---
const one = false;
const two = true;
const three = true;
const four = false;
---
<Switch>
    <h1>Default is True</h1>
    <When slot="1" {one} {four}>
        <h1>One is True</h1>
    </When>
    <When slot="2" {two} {three}>
        <h1>Two is True</h1>
    </When>
</Switch>
```
```html
<h1>Two is True</h1>
```

### Using [`name`](https://github.com/BryceRussell/astro-headless-ui/wiki/Switch#name-string) prop and named slots

This example will render a random slot every time it gets rendered

```jsx
<Switch name={Math.floor(Math.random() * 3)+''}>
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