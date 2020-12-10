This Theme supports the WordPress Gutenberg Editor and comes with a pre-defined set of customisable features and functions.

## Colours

There are two sets of pre-defined colours available for development. If the same colour name (e.g. `primary`) is defined in both arrays, make sure that they both have the same value.

### Theme Colour arrays

The `theme_colors` array in _assets/settings.json_ contains values which are for hard-coded rules in the Theme's CSS. These are automatically loaded into the CSS as CSS Variables on the `:root` element.

The `gutenberg_colors` array in _assets/settings.json_ contains colours which are loaded in the Gutenberg Editor's colour picker. ([View code](https://github.com/SayHelloGmbH/hello-roots/blob/master/src/Package/Gutenberg.php#L75).) These values are added to the CSS as CSS helper classes in the syntax `.has-[KEY]-color` and `.has-[KEY]-background-color`.

There are two arrays because you may want to have colours defined in the Theme CSS which aren't available for selection in the Gutenberg colour palette.

[View CSS generation code](https://github.com/SayHelloGmbH/hello-roots/blob/master/.build/assets/styles/_____generic/_colors.scss)

## Block Variations

The Gutenberg Editor allows us to register custom Block Styles for a particular Block. A Block Variation allows us to add other variations on a Block, in which the default settings are different from the regular Block. For example, the `core/heading` Block's standard `level` is 2; we can create a Block Variation of core/heading called “Heading H3”, in which the standard `level` is 3. This is still a `core/heading` block, with all the usual options, but one which starts out as an H3, not an H2. 

Using the regular block, we look for “Heading” in the Block Editor. Using a series of Block Variations, we could allow the user to use the keyboard-entry method e.g. `/h3`, which would add a core/heading Block with the `level` pre-set at 3. Not necessary, but handy for users who prefer using the keyboard to write their content.

A full article about this technique is online at [CSS Tricks](https://css-tricks.com/how-to-use-block-variations-in-wordpress/).

## unregisterBlockType and unregisterBlockVariation

### Block Types

For some projects, it may make sense to completely remove some Block Types from the Theme altogether, in order to simplify the editorial process. For the simple removal of a Block Type, use `unregisterBlockType`, as shown in [this code example](https://github.com/SayHelloGmbH/hello-roots/blob/master/.build/assets/gutenberg/unregister-block-type/index.jsx).

#### Get all block types

```jsx
import { getBlockTypes } from '@wordpress/blocks';
console.log(getBlockTypes());
```

### Block Variations

Some core Blocks contain Variations: for example, the embed blocks like _Twitter_ and _YouTube_ are all variations of the `core/embed` block, and the `core/social-link` block contains variations like _Facebook_, `YouTube` or even `Amazon`.

To programmatically remove a variation from a block type, use `unregisterBlockVariation('core/embed', 'animoto');`.

**Important note**: removing a block variation from `core/embed` will **not** disallow embedding of that type. It only removes the block variation from the block editor. The base function in `core/embed` will convert **any URL** it understands using [oEmbed](https://wordpress.org/support/article/embeds/).

If you want to block all embeds, then use `unregisterBlockType` to remove `core/embed`.

#### Get all block variations

```jsx
import { getBlockVariations } from '@wordpress/blocks';
console.log(getBlockVariations('core/embed'));
```