## Colors

The SCSS compilation process reads in the colors defined in the [settings file](https://github.com/SayHelloGmbH/hello-roots/blob/master/assets/settings.json#L2) and automatically generates a range of CSS variables for use in the Theme CSS. 

### Theme colors

The colors from `theme_colors` generate CSS variables (like `--color-red`) for use when programming the CSS. 

### Gutenberg colors

Colors which are provided by WordPress Core (since 5.8 via _theme.json_) are accessible as e.g. `--wp--preset--color--primary`. The values for these colors - which must be defined in the _theme.json_ file - are loaded as [Custom Properties](https://developer.mozilla.org/en-US/docs/Web/CSS/--*) by WordPress Core in the `head`of the page.

## CSS Custom Property support for older browsers

IE11 doesn't support CSS variables. In order to make them work, the JavaScript solution 
provided by **css-vars-ponyfill** ([Github](https://github.com/jhildenbiddle/css-vars-ponyfill)) is 
included as an [NPM dependency](https://www.npmjs.com/package/css-vars-ponyfill). The code 
is executed from within the compiled ui.js file by [this included snippet](https://github.com/SayHelloGmbH/hello-roots/blob/master/.build/assets/scripts/ui/cssvars.js).