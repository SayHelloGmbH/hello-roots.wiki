This Theme supports the WordPress Gutenberg Editor and comes with a pre-defined set of customisable features and functions.

## Colours

* [[Gutenberg colours]]

## Block Variations

The Gutenberg Editor allows us to register custom Block Styles for a particular Block. A Block Variation allows us to add other variations on a Block, in which the default settings are different.

For example, `core/heading`'s standard `level` is 2. We can create a Block Variation called “Heading H3”, in which the standard `level` is 3. This is still a `core/heading` block, with all the usual options, but one which starts out as an `H3`, not an `H2`. 

Using the regular block, we look for “Heading” in the Block Editor. Using a series of Block Variations, we could allow the user to use the keyboard-entry method e.g. `/h3`, which would add a core/heading Block with the `level` pre-set at 3. Not necessary, but handy for users who prefer using the keyboard to write their content.

A full article about this technique is online at [CSS Tricks](https://css-tricks.com/how-to-use-block-variations-in-wordpress/).

## unregisterBlockType and unregisterBlockVariation

### Block Types

For some projects, it may make sense to completely remove some Block Types from the Theme altogether, in order to simplify the editorial process. For the simple removal of a Block Type, use `unregisterBlockType`, as shown in [this code example](https://github.com/SayHelloGmbH/hello-roots/blob/master/.build/assets/gutenberg/unregister-block-type/index.js). 

Note the special forced dependency definition [in this commit](https://github.com/SayHelloGmbH/hello-roots/commit/446481d5c029e12a2eec3e6104c712436048ce49) which is required in order to get `domReady` working.

#### Get all block types

```jsx
import { getBlockTypes } from '@wordpress/blocks';
console.log(getBlockTypes());
```

### Block Variations

Some core Blocks contain Variations: for example, the embed blocks like _Twitter_ and _YouTube_ are all variations of the `core/embed` block, and the `core/social-link` block contains variations like _Facebook_, `YouTube` or even `Amazon`.

To programmatically remove a variation from a block type, use `unregisterBlockVariation('core/embed', 'animoto');`.

**Important note**: removing a block variation from `core/embed` will **not** disallow embedding of that type. It only removes the block variation from the block editor. The base function in `core/embed` will convert **any URL** it understands using [oEmbed](https://wordpress.org/support/article/embeds/). If you need to retain support for some embeds but explicitly block others, then you can use the [`wp_oembed_remove_provider`](https://developer.wordpress.org/reference/functions/wp_oembed_remove_provider/) function in PHP.

If you want to block all embeds, then use `unregisterBlockType` to remove `core/embed`.

#### Get all block variations

```jsx
import { getBlockVariations } from '@wordpress/blocks';
console.log(getBlockVariations('core/embed'));
```
