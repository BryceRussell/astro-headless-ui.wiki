## `0.12`

- Added [`defaults`](https://github.com/BryceRussell/astro-headless-ui/wiki/Navigation#defaults-linkprops) prop to [`<Navigation>`](https://github.com/BryceRussell/astro-headless-ui/wiki/Navigation)

## `0.11`

- Added `before` and `after` prop to `<Pagination>` to give more control over which links are displayed
- Added `hide` prop to `<AnimatedSpriteSheet>` as an option to hide the default animation element

## `0.10`

- Fixed `<AnimatedSpriteSheet>`, all spritesheet orientations should now work (`horizontal`, `vertical`, and `grids`)

## `0.09`

- Added `<AnimatedSpriteSheet>`, a CSS stylesheet template for animating spritesheets using CSS `keyframe` animations
- Refactor `<Map>` component
  - Data is now passed like this: `<Map {...array}>`
  - Ditch prop abstraction of `Array.prototype` methods like `reverse` and `filter` in favor of using `.` dot notation when passing array
  - Added ability use named slots to target an index for alternative render