Font sizes are defined in the [settings file](https://github.com/SayHelloGmbH/hello-roots/blob/master/assets/settings.json#L69) 
and can be adapted or extended as required for each project. These CSS variables 
should be used wherever possible, instead of using `rem-calc` for individual 
font sizes in the CSS code. This ensures a cleaner sizing logic and consistent results.

CSS variables are automatically created from the values in the [settings file](https://github.com/SayHelloGmbH/hello-roots/blob/master/assets/settings.json). This 
calculation takes place within the 
[_typography.scss](https://github.com/SayHelloGmbH/hello-roots/blob/master/.build/assets/styles/_____elements/_typography.scss) 
file. Numeric values will be converted to REM values automatically, using the [SCSS function `rem-calc`](https://github.com/SayHelloGmbH/hello-roots/blob/master/.build/assets/styles/_______tools/mixins/_typography.scss#L6).

## Standard values

```css
--font-size-rem-base: 16px;
--font-size-xsmall: 0.75rem;
--font-size-small: 0.875rem;
--font-size-regular: 1rem;
--font-size-medium: 1.125rem;
--font-size-large: 1.3125rem;
--font-size-xlarge: 1.5rem;
```

## Heading sizes

The initial version of this Theme contains hierarchical size values for H1-H6 in 
the [settings file](https://github.com/SayHelloGmbH/hello-roots/blob/master/assets/settings.json), 
which are added to the CSS file as CSS variables. These values are then applied to 
the elements in the [typography SCSS](https://github.com/SayHelloGmbH/hello-roots/blob/master/.build/assets/styles/_____elements/_typography.scss#L198) file.

The current version does not allow different sizes at different breakpoints. This 
feature is in development.

### Small or large

A Gutenberg script registers [additional, optional styles](https://github.com/SayHelloGmbH/hello-roots/blob/master/.build/assets/gutenberg/block-styles/index.jsx) for `core/heading` blocks, which 
allows the author to change the size of a subtitle. This uses the CSS `calc()` function and 
the CSS variables generated from the settings file.

## rem-calc

So that pixel values can easily be converted to REM values - and thereby support 
accessibility settings in the visitor's browser - the base value `rem-base` must be 
defined in the settings file. The `rem-calc` function uses this value (e.g. 16) 
to convert the pixel value (e.g. 24px) to a REM value (e.g. 1.5rem).

When working on a site concept and design, the base font size of 16px should be 
retained if possible, in order to simplify font sizing calculations and to avoid 
potential conflicts between the base REM size and the text size in the content.