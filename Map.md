Similar to `.map()` but you can target indexes of array for alternative render using slots

## Features

- Target index for alternative render using slots
- Use negative indexes to target end of array
- Access item in array as slot function argument
- Nested mapping is easier

## When do I use this?

Use this component when your trying to use `.map()` but want to target different indexes for alternative render, this component also makes it easier to do nested `.map()` functions

## How to Use

```jsx
<ul>
  <Map {...[...'12345']}>
    {i => <li>{i}</li>}
    <li slot="2">{i} Index #2</li>
    <last slot="-1">{i => <li>{i} Last Item</li>}</last>
  </Map>
</ul>
```
**Output**:
```html
<ul>
  <li>1</li>
  <li>2</li>
  <li>3 Index #2</li>
  <li>4</li>
  <li>5 Last Item</li>
</ul>
```

## Props

### `{...any[]}`

There are no traditionaly named props, instead this component expects an array to be spread over its props like:

```jsx
<Map {...[1, 2, 3]}>
```

## Slot Arguments

All slots have access to the corresponding indexes item in array

```jsx
<Map {...[...'12345']}>
  {i => <li>{i}</li>}
  <second slot="1">
    {i => <li>{i} Two</li>}
  </second>
  <last slot="-1">
    {i => <li>{i} Last</li>}
  </last>
</Map>
```
**Output**:
```
<li>1</li>
<li>2 Second</li>
<li>3</li>
<li>4</li>
<li>5 Last</li>
```

## Slots

## `default`

Default/fallback render if no slot is defined

### `[number]`

Target an index using a number as a named slot, use negative numbers to target the end of the array (`-1` targets last item in array)

## Examples

### Nested mapping

```jsx
<Map {...['one', 'two', 'three', 'four', 'five', 'six', 'seven', 'eight', 'nine', 'ten']}>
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
