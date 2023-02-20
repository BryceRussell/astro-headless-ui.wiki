Similar to using `.map()` but customizable using slots, can also loop `x` number of times

## Features

- Target index for alternative render using slots
- Use negative indexes to target end of array
- Access item in array as slot function argument
- Makes loops easier
- Nested mapping is easier

## When do I use this?

Use this component when your trying to use `.map()` but want to target different indexes for alternative render, or you want to loop `x` number of times

## How to Use

```jsx
<For {...['one', 'two', 'three']}>
    {i => <li>{i}</li>}
</For>
```
```html
<li>one</li>
<li>two</li>
<li>three</li>
```
**[Examples](https://github.com/BryceRussell/astro-headless-ui/wiki/For/#examples)**

## Props

### `{...any[]}`

**[Example](https://github.com/BryceRussell/astro-headless-ui/wiki/For/#basic-example)**

This component expects an array to be spread over its props like:

```jsx
<For {...[1, 2, 3]}>
```

> **Note**: You cannot use the `loop` prop when using spread syntax `<For {...[]}>`

### `loop?: number`

**[Example](https://github.com/BryceRussell/astro-headless-ui/wiki/For/#using-loop-prop)**

Make loops x number of times, returns current index as slot argument

> **Note**: You cannot use the spread syntax `<For {...[]}>` when using the `loop` prop

## Slot Arguments

**[Example](https://github.com/BryceRussell/astro-headless-ui/wiki/For/#using-slot-arguments)**
Access current value in array using slot function arguments
```ts
interface Arguments {
    value: any;
    index: number;
    array: any[];
}
```
```jsx
<For {...['one', 'two', 'three']}>
    {(value, index, array) => ...}
</For>
```

## Slots

### `default`

Default/fallback render if no slot is defined

### `[number]`

**[Example](https://github.com/BryceRussell/astro-headless-ui/wiki/For/#target-indexes-using-named-slots)**

Target an index in passed array using a number as a named slot

Use negative numbers to target the end of the array (`-1` targets last item in array)

## Examples

### Basic example

```jsx
<For {...['one', 'two', 'three']}>
    {i => <li>{i}</li>}
</For>
```
```html
<li>one</li>
<li>two</li>
<li>three</li>
```

### Using [`loop`](https://github.com/BryceRussell/astro-headless-ui/wiki/For/#loop-number) prop

```jsx
<For loop={3}>
    {i => <li>{i}</li>}
</For>
```
```html
<li>0</li>
<li>1</li>
<li>2</li>
```

### Target an index using a named slot

```jsx
<For {...['one', 'two', 'three']}>
  {i => <li>{i}</li>}
  <second slot="1">
    {i => <li>{i} (Second)</li>}
  </second>
</For>
```
```html
<li>one</li>
<li>two (Second)</li>
<li>three</li>
```

### Target end of array using negative named slots

```jsx
<For {...['one', 'two', 'three']}>
  {i => <li>{i}</li>}
  <last slot="-1">
    {i => <li>{i} (last)</li>}
  </last>
</For>
```
```html
<li>one</li>
<li>two</li>
<li>three (last)</li>
```

### Nested mapping

```jsx
<For {...['one', 'two', 'three']}>
  {i => <li>
    {i}
    <ul>                       
      <For {...i}>
        {i => <li>{i}</li>}
      </For>
    </ul>
  </li>}
</For>
```