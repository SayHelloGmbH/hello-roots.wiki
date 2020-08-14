Breakpoint sizes are defined with numeric pixel values in the [settings file](https://github.com/SayHelloGmbH/hello-roots/blob/master/assets/settings.json#L99) and can be adapted or extended 
as required for each project. No CSS variables are created because they cannot 
be used in `@media` queries and that is the only place where the breakpoint 
values are used.

The pixel values are converted to EM values by dividing them by 16(px). This is 
in order to support accessibility settings in the visitor's browser and is 
based on the default font size in all modern browsers.

* The standard values must include the 'zero' entry.
* The standard breakpoints `wordpress_small` (600px) and 
`wordpress_medium` (783px) relate to the breakpoints used by WordPress Core and within 
the standard CSS delivered for the Block Editor.

## for-screen-min, for-screen-max

The `for-screen-min` and `for-screen-max` mixins can be used to wrap CSS 
definitions which only apply at the appropriate screen sizes. The codebase also 
includes helper mixins (like `tablet` or `desktop`) which are shortcuts to the 
`for-screen-` mixins.

```scss
.c-nav--mobile {
	@include desktop {
		display: none;
	}
}
```

## breakpointPixels

The [`breakpointPixels` function](https://github.com/SayHelloGmbH/hello-roots/blob/master/.build/assets/styles/_______tools/mixins/_breakpoints.scss#L1) can be used as part of an unusual `@media` query. For example:

```scss
@media screen and (min-width: #{breakpointPixels(tablet_width)}) and (max-height: #{breakpointPixels(tablet_height)}))  {
	…
}
```