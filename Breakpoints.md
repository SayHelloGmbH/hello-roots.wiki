Breakpoint sizes are defined with numeric pixel values in the [settings file](https://github.com/SayHelloGmbH/hello-roots/blob/master/assets/settings.json#L99) and can be adapted or extended 
as required for each project. No CSS variables are created because they cannot 
be used in `@media` queries and that is the only place where the breakpoint 
values are used.

The pixel values are converted to EM values by dividing them by 16(px). This is 
in order to support accessibility settings in the visitor's browser and is 
based on the default font size in all modern browsers.

* The standard values must include the 'zero' entry.
* The standard breakpoints `wordpress_small` (600px) and `wordpress_medium` 
(783px) relate to the breakpoints used by WordPress Core and within 
the standard CSS delivered for the Block Editor.

## Constraints, `.alignwide` and `.alignfull`

Blocks in the WordPress Block Editor can be set to a maximum width of "narrow" (usually 
the standard value), "wide" or "full". The layout rules are implemented by using a 
`max-width` on the element, which is set using a CSS variable like `--constraint-wide`.

The values for each "constraint" are [created during the CSS build](https://github.com/SayHelloGmbH/hello-roots/blob/master/.build/assets/styles/_trumps/_breakpoints.scss) from the `breakpoints` 
array in the JSON settings file. Every entry in this array generates a CSS variable. 
The values are usually pixel values, but strings like "100%" or "64rem" are also 
supported.

Numeric values (but not percentage values) are automatically converted to REM values, 
in order to support a visitor's browser preferences for enlarged or reduced-size text. 
This calculation is based on the value of [rem-base in the settings file](https://github.com/SayHelloGmbH/hello-roots/blob/master/assets/settings.json#L64).

## The `breakpoint` mixin

A mixin called `breakpoint` can be used to wrap CSS definitions which only apply at, 
above or below the appropriate screen sizes. The standard usage is:

```scss
@include breakpoint(tablet){
	// Rules which are valid at the breakpoint 'tablet' and larger
}
@include breakpoint(tablet up){
	// Rules which are valid at the breakpoint 'tablet' and larger
}
@include breakpoint(tablet down){
	// Rules which are valid at the breakpoint 'tablet' and smaller
}
```

A more complex example, which allows the combination of multiple breakpoints.

```scss
.wp-block-column {
	@include breakpoint(wordpress_small up) {
		@include breakpoint(wordpress_medium down) {
			&:nth-child(2n) {
				margin-left: var(--column-grid-gap);
			}
		}
	}
}
```

## `for-screen-min`, `for-screen-max`, `for-screen`

The `for-screen-min`, `for-screen-max` and  `for-screen` mixins can be used to wrap CSS 
definitions which only apply at the appropriate screen sizes. The codebase may 
also include helper mixins (like `tablet` or `laptop`) which are shortcuts to the 
`for-screen-` mixins. These mixins are retained from former versions of the code 
base in order to maintain legacy understanding and support.

```scss
.c-nav--mobile {
	@include for-screen-min(tablet) {
		display: none;
	}
}
```