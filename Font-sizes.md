Font sizes are defined in the [settings file](https://github.com/SayHelloGmbH/hello-roots/blob/master/assets/settings.json#L69) 
and can be adapted or extended as required for each project. These CSS variables 
should be used wherever as possible, instead of using `rem-calc` for individual 
font sizes in the codebase. This ensures a cleaner sizing logic and consistent results.

CSS variables are automatically created with the appropriate values within the 
[_____elements/_typography.scss](https://github.com/SayHelloGmbH/hello-roots/blob/master/.build/assets/styles/_____elements/_typography.scss#L10) file. Numeric 
values will be converted to REM values automatically, using the [SCSS function `rem-calc`](https://github.com/SayHelloGmbH/hello-roots/blob/master/.build/assets/styles/_______tools/mixins/_typography.scss#L6).

## Standard values

```css
--font-size-rem-base: 1rem;
--font-size-xsmall: 0.75rem;
--font-size-small: 0.875rem;
--font-size-regular: 1rem;
--font-size-medium: 1.125rem;
--font-size-large: 1.3125rem;
--font-size-xlarge: 1.5rem;
```

## rem-calc

So that pixel values can easily be converted to REM values - and thereby support 
accessibility settings in the visitor's browser - the base value [`rem-base`](https://github.com/SayHelloGmbH/hello-roots/blob/master/assets/settings.json#L70) must be defined in the settings file. 
The `rem-calc` function uses this value (e.g. 16) to convert the pixel value (e.g. 24px) 
to a REM value (e.g. 1.5rem).