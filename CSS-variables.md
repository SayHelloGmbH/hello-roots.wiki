## Colors

The SCSS compilation process reads in the colors defined in the [settings file](https://github.com/SayHelloGmbH/hello-roots/blob/master/assets/settings.json#L2) and 
automatically generates a range of CSS variables for use in the Theme CSS. 

### Theme colors

The colors from `theme_colors` generate CSS variables (like `--color-red`) for use when programming the CSS.

```css
:root {
	--color-red: #da0201;
	--color-red-dark: #a60000;
}
```

### Gutenberg colors

The colors from `gutenberg_colors` generate class names and CSS variable assignments, so 
that they apply to elements colored by manual changes in the editor.

```css
.has-red-color {
	color: var(--color-red);
}
```

### Code and the cascade

This code is in the [_trumps/_colors.scss](https://github.com/SayHelloGmbH/hello-roots/blob/master/.build/assets/styles/_trumps/_colors.scss) 
file because the class names like `.has-red-color` have to be at the 
bottom of the cascade in the generated CSS file. This is because these class 
names are implemented when the editor has manually selected a color for an 
element, so they have to override the “standard” color.

## Generated CSS
```css
.wp-block-example {
	&__title {
		color: var(--color-black);
	}
}

/* This takes priority because it's further down the cascade. */
.has-red-color {
	color: var(--color-red);
}
```

## assets.json
```json
"theme_colors": {
	"red": {
		"base": "#da0201",
		"dark": "#a60000"
	},
	"yellow": {
		"base": "#f9ca32",
		"dark": "#c7a228"
	},
	"green": {
		"base": "#338f5d",
		"dark": "#215c3b"
	},
	"blue": {
		"base": "#4665b0",
		"dark": "#32487d"
	},
	"black": {
		"base": "#000",
		"ghost10": "rgba(0,0,0,.1)"
	},
	"gray": {
		"xdark": "#222",
		"dark": "#333",
		"mid": "#666",
		"light": "#999",
		"xlight": "#f0f0f0"
	},
	"white": {
		"base": "#fff",
		"ghost10": "rgba(255,255,255,.1)"
	}
},
```

## CSS Variable support for oder browsers

IE11 doesn't support CSS variables. In order to make them work, the JavaScript solution 
provided by **css-vars-ponyfill** ([Github](https://github.com/jhildenbiddle/css-vars-ponyfill)) is 
included as an [NPM dependency](https://www.npmjs.com/package/css-vars-ponyfill). The code 
is executed from within the compiled ui.js file by [this included snippet](https://github.com/SayHelloGmbH/hello-roots/blob/master/.build/assets/scripts/ui/cssvars.js).