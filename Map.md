Similar to `.map()` but you can target indexes of array for alternative render using slots

## Features

- Target index for alternative render using slots
- Use negative indexes to target end of array
- Access item in array as slot function argument
- Makes loops easier
- Nested mapping is easier

## When do I use this?

Use this component when your trying to use `.map()` but want to target different indexes for alternative render, or you want to loop X number of times

## How to Use

```jsx
<Map {...['one', 'two', 'three']}>
    {i => <li>{i}</li>}
</Map>
```
```html
<li>one</li>
<li>two</li>
<li>three</li>
```
**[Examples](https://github.com/BryceRussell/astro-headless-ui/wiki/Map/#examples)**

## Props

### `{...any[]}`

**[Example](https://github.com/BryceRussell/astro-headless-ui/wiki/Map/#basic-example)**

This component expects an array to be spread over its props like:

```jsx
<Map {...[1, 2, 3]}>
```

> **Note**: You cannot use the `loop` prop when using spread syntax `<Map {...[]}>`

### `loop?: number`

**[Example](https://github.com/BryceRussell/astro-headless-ui/wiki/Map/#using-loop-prop)**

Make the map loop x number of times, returns current index as slot argument

> **Note**: You cannot use the spread syntax `<Map {...[]}>` when using the `loop` prop

## Slot Arguments

**[Example](https://github.com/BryceRussell/astro-headless-ui/wiki/Map/#using-slot-arguments)**
Access current value in array using slot function arguments
```ts
interface Arguments {
    value: any;
    index: number;
    array: any[];
}
```
```jsx
<Map {...['one', 'two', 'three']}>
    {(value, index, array) => ...}
</Map>
```

## Slots

### `default`

Default/fallback render if no slot is defined

### `[number]`

**[Example](https://github.com/BryceRussell/astro-headless-ui/wiki/Map/#target-indexes-using-named-slots)**

Target an index in passed array using a number as a named slot

Use negative numbers to target the end of the array (`-1` targets last item in array)

## Examples

### Basic example

```jsx
<Map {...['one', 'two', 'three']}>
    {i => <li>{i}</li>}
</Map>
```
```html
<li>one</li>
<li>two</li>
<li>three</li>
```

### Using [`loop`](https://github.com/BryceRussell/astro-headless-ui/wiki/Map/#loop-number) prop

```jsx
<Map loop={3}>
    {i => <li>{i}</li>}
</Map>
```
```html
<li>0</li>
<li>1</li>
<li>2</li>
```

### Using slot arguments

```jsx
<Map {...['one', 'two', 'three']}>
  {i => <li>{i}</li>}
  <second slot="1">
    {i => <li>{i} (Second)</li>}
  </second>
</Map>
```
```html
<li>one</li>
<li>two (Second)</li>
<li>three</li>
```

### Target indexes using named slots

```jsx
<Map {...['one', 'two', 'three']}>
  {i => <li>{i}</li>}
  <last slot="-1">
    {i => <li>{i} (last)</li>}
  </last>
</Map>
```
```html
<li>one</li>
<li>two</li>
<li>three (last)</li>
```

### Nested mapping

```jsx
<Map {...['one', 'two', 'three']}>
  {i => <li>
    {i}
    <ul>                       
      <Map {...i}>
        {i => <li>{i}</li>}
      </Map>
    </ul>
  </li>}
</Map>
```