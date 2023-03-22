Conditionally wrap elements

**Example**:

```jsx
---
import { Rating } from 'astro-headless-ui';
---
<Wrap wrap={true} as="div" class="test">
 <a href="#">Link</a>
</Wrap>

<Wrap wrap={false} as="div">
  <a href="#">Link</a>
</Wrap>
```

```html
<div class="test">
  <a href="#">Link</a>
</div>

<a href="#">Link</a>
```

## Props

### `wrap: boolean`

Toggles the wrapping element on/off

### `as: string`

The tag name of the element

### `...attrs`

All other props are spread onto the wrapping element as attributes
