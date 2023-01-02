## Features

- Target index for alternative render using slots
- Use negative numbers as named slot to target end of array
- Access item in array as slot function argument
- Nested mapping is easier

## When do I use this?

Use this component when your trying to use `.map()` but want to target an index for alternative render, this component also makes it easier to do nested `.map()` functions

## How to Use

```jsx
<ul>
  <Map {...[...'1234567890']}>
    {i => <li>{i}</li>}
    <li slot="5">{i} Index #5</li>
    <last slot="-1">{i => <li>Last Item: {i}</li>}</last>
  </Map>
</ul>
```
**Output**:
```html
<ul>
  <li></li>
  <li></li>
  <li></li>
  <li></li>
</ul>
```

