## Alternative color calculation function

The following alternative color calculation adds `!important` in the editor context, in order to work around a very specific CSS rule generated through the [gulp-editor-styles](https://www.npmjs.com/package/gulp-editor-styles) technique.

```scss
/**
 * This function returns the color marked with !important
 * in the edit context, in order to override some specific
 * Gutenberg default styles.
 * It also provides the option to call c(inherit) (for the 
 * same reasons), without defining 'inherit' in your 
 * settings.json file.
 */
@function color($color: text, $tone: 'base') {
	@if $color == 'inherit' {
		@if $context == 'edit' {
			@return inherit !important;
		} @else {
			@return inherit;
		}
	} @else {

		@if map-has-key($theme_colors, $color) {
			@if map-has-key(map-get($theme_colors, $color), $tone) {
				@if $context == 'edit' {
					@if $tone == 'base' {
						@return var(--color-#{$color}) !important;
					} @else {
						@return var(--color-#{$color}-#{$tone}) !important;
					}
				} @else {
					@if $tone == 'base' {
						@return var(--color-#{$color});
					} @else {
						@return var(--color-#{$color}-#{$tone});
					}
				}
			}
			@warn "Unknown tone `#{$tone}` of #{$color}.";
			@return null;
		}
		@warn "Unknown `#{$color}` in $colors.";
	}
	@return null;
}
```