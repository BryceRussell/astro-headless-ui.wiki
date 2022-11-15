CSS stylesheet template for animating spritesheets using `keyframe` animations

Supports horizontal, vertical, and grid spritsheets

**Example**:

![Example of a spritehseet being animated](https://raw.githubusercontent.com/BryceRussell/astro-headless-ui/master/examples/animated-spritesheet/example-1.gif)
![Spritesheet being animated in example](https://raw.githubusercontent.com/BryceRussell/astro-headless-ui/master/examples/animated-spritesheet/example-2.png)

```tsx
<AnimatedSpriteSheet
    url="/boom.png"
    name="boom"
    height={605}
    width={1207}
    cols={8}
    rows={4}
/>
```

**Using the animation**:

To use the animation add the class (`{name}-animation`) to an element

**Example**: 

```html
<div class="boom-animation"></div>
```

## Props

### `name: string`

Name of the animation

Used to create class for your animation: `{name}-animation`

### `url: string`

A css `url()` to the spritesheet image

### `height: number`

Height of spritesheet in `px`

### `width: number`

Width of spritesheet in `px`

### `cols?: number`

**Default**: `1`

Number of columns in spritesheet

### `rows?: number`

**Default**: `1`

Number of rows in spritesheet

### `speed?: number`

Speed in `ms`

**Default**: `1000`

### `hide?: boolean`

**Default**: `false`

Hide the default element created to show off animation (`<div class='{name}-animation'></div>`) so you can add the class to your own element

**Note**: To use the animation add the class (`{name}-animation`) to an element
