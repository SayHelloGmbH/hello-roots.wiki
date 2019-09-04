## Alternative color calculation function

```scss
/**
 * This function returns the color marked with !important
 * in the edit context, in order to override some specific
 * Gutenberg default styles.
 * It also provides the option to call c(inherit) or 
 * c(transparent) (for the same reasons), without defining 
 * these keywords in your settings.json file.
 */
@function color($color: text, $tone: 'base') {
	@if $color == inherit {
		@if $context == edit {
			@return inherit !important;
		} @else {
			@return inherit;
		}

	} @else 
	if $color == transparent {
		// RGBA because of freaky Safari on iOS
		@if $context == 'edit' {
			@return rgba(0,0,0,0) !important;
		} @else {
			@return rgba(0,0,0,0);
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