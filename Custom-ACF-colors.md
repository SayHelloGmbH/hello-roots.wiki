When using the [ACF color picker](https://www.advancedcustomfields.com/resources/color-picker/) 
for a Block or a Theme Option, it can often make sense to customise the pre-defined colors so 
that they match the Theme colors. This can easily be achieved by adding a set of colors to the 
[settings.json](https://github.com/SayHelloGmbH/hello-roots/blob/master/assets/settings.json) file 
and then pulling them in using ACF's [acf/input/admin_footer hook](https://www.advancedcustomfields.com/resources/acf-input-admin_footer/).

We use the *acf_colors* set and not the *gutenberg_colors* set because the ACF color palette 
is difficult to use if there are more than 6-8 colors. The native Gutenberg color picker can 
handle many more colors, which is better suited for e.g. a range of pre-defined grayscale tones.

## assets.json
```json
"acf_colors": {
	"red": "#da0201",
	"yellow": "#f9ca32",
	"green": "#338f5d",
	"blue": "#4665b0",
	"black": "#000",
	"gray": "#7e7777",
	"white": "#fff"
},
```

## ACF Package
```php
add_action('acf/input/admin_footer', [$this, 'colorPalette']);

public function colorPalette()
{

	$settings = sht_theme()->getSettings();

	if (empty($settings['acf_colors'])) {
		return;
	}

	$colors = [];

	foreach ($settings['acf_colors'] as $color_key => $color) {
		$colors[] = '"'.$color.'"';
	}

	if (empty($colors)) {
		return;
	}

	printf(
		'<script type="text/javascript">(function($) {
			acf.add_filter("color_picker_args", function( args, $field ){
				args.palettes = [%s];
				return args;
			});
		})(jQuery);</script>',
		implode(',', $colors)
	);
}

```