# Introduction

Astro Headless UI is a collection of headless components and utilities for Astro

## Components

**[`<AnimatedSpriteSheet>`](https://github.com/BryceRussell/astro-headless-ui/wiki/AnimatedSpriteSheet)**
**[`<Link>`](https://github.com/BryceRussell/astro-headless-ui/wiki/Link)**
**[`<Navigation>`](https://github.com/BryceRussell/astro-headless-ui/wiki/Navigation)**
**[`<Breadcrumb>`](https://github.com/BryceRussell/astro-headless-ui/wiki/Breadcrumb)**
**[`<Paginate>`](https://github.com/BryceRussell/astro-headless-ui/wiki/Paginate)**
**[`<Pagination>`](https://github.com/BryceRussell/astro-headless-ui/wiki/Pagination)**
**[`<Rating>`](https://github.com/BryceRussell/astro-headless-ui/wiki/Rating)**
**`<Map>`**
**`<NoScriptProp>`**
**`<ScrollProp>`**
**`<MouseProp>`**
**`<NetworkProp>`**

## Slots API

Components take advantage of [Astro's slots API](https://docs.astro.build/en/core-concepts/astro-components/#slots) to give complete control over rendering

### Named Slots

Pass an element to a slot using the `slot` attribute

```html
<Rating total="5" active="2.5">
    <Icon slot="active" name="codicon:star-full"></Icon>
    <Icon slot="half" name="codicon:star-half"></Icon>
    <Icon slot="disabled" name="codicon:star-empty"></Icon>
</Rating>
```

### Slot Functions

Components can pass arguments to slot functions

**Example**:

```tsx
<Pagination>
  {page => <a href={page.href}>{page.number}</a>}
</Pagination>
```

**Note**: To pass a slot function to a named slot the function must be wrapped in a valid HTML element and a `slot` attribute, this 'wrapper' element does not get rendered in the final output.

**Example**:

```tsx
<Pagination>
  <active slot="active">
    {page => <a href={page.href}>{page.number}</a>}
  </active>
</Pagination>
```

## Examples

**Page navigation**:
```tsx
<Pagination url="/posts" total={page.last} current={page.current}>
  <active slot="active">{page => <span>{page.number}</span>}</active>
  <span slot="disabled">...</span>
  {page => <a href={page.href}>{page.number}</a>}
</Pagination>
```

## To Do

- Add to AnimateSpriteSheet the ability to attach the animation to scrolling using `<ScrollProp>` 
- Add `<DeviceMotionProps>`, `<WheelProps>`, and other web API to CSS variable scripts