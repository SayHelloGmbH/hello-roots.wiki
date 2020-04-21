This Theme supports the WordPress Gutenberg Editor and comes with a pre-defined set of customisable features and functions.

## Colours

There are two sets of pre-defined colours available for development. If the same colour name (e.g. `primary`) is defined in both arrays, make sure that they both have the same value.

### Theme Colour arrays

The `theme_colors` array in _assets/settings.json_ contains values which are for hard-coded rules in the Theme's CSS. These are automatically loaded into the CSS as CSS Variables on the `:root` element.

The `gutenberg_colors` array in _assets/settings.json_ contains colours which are loaded in the Gutenberg Editor's colour picker. ([View code](https://github.com/SayHelloGmbH/hello-roots/blob/master/src/Package/Gutenberg.php#L75).) These values are added to the CSS as CSS helper classes in the syntax `.has-[KEY]-color` and `.has-[KEY]-background-color`.

There are two arrays because you may want to have colours defined in the Theme CSS which aren't available for selection in the Gutenberg colour palette.

[View CSS generation code](https://github.com/SayHelloGmbH/hello-roots/blob/master/.build/assets/styles/_____generic/_colors.scss)

