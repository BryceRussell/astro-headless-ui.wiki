# Introduction

Astro Headless UI is a component library that gives users complete control over how their components are rendered and offers utilities to make creating websites easier

## Slots API

This library mostly takes advantage of Astro's slot API to give complete control over how a component is rendered

Slots can be used two different ways

### Slot

Pass an element to a slot using the `slot` attribute

```html
<a slot="active" href="#">Link</a>
```

### Slot Function

Use arguments passed by the component in a function to create a template for rendering

Slot functions must be wrapped in an fragment like element with the `slot` attribute to be passed correctly, these elements do not get rendered and are only required to pass the function into the slot 

**Example**:

This example uses the same tag on the wrapping element as the slot name (`active`) for semantics but this tag can be any lowercase string ('fragment', 'link', 'f', 'a', etc) and does not get rendered in the final output

```tsx
<active slot="active">
    {link => <a href={link.href}>{link.text}</a>}
</active>
```

## Components

### [`<Link>`](https://github.com/BryceRussell/astro-headless-ui/wiki/Link)
### [`<Breadcrumb>`](https://github.com/BryceRussell/astro-headless-ui/wiki/Breadcrumb)
### [`<Paginate>`](https://github.com/BryceRussell/astro-headless-ui/wiki/Paginate)
### [`<Pagination>`](https://github.com/BryceRussell/astro-headless-ui/wiki/Pagination)
### [`<Rating>`](https://github.com/BryceRussell/astro-headless-ui/wiki/Rating)

## To Do

- Write documentation for all components (5/13)
- Change `<Pagination>`'s `middle` prop into a `before` and `after` prop for more control
- Fix AnimateSpriteSheet to work with rectangular grids
- Add to AnimateSpriteSheet the ability to attach the animation to scrolling using `<ScrollProp>` 
- Add `<DeviceMotionProps>`, `<WheelProps>`, and other helpful web API to CSS variable components