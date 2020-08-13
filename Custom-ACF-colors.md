When using the [ACF color picker](https://www.advancedcustomfields.com/resources/color-picker/) 
for a Block or a Theme Option, it can often make sense to customise the pre-defined colors so 
that they match the Theme colors. This can easily be achieved by adding a set of colors to the 
[settings.json](https://github.com/SayHelloGmbH/hello-roots/blob/master/assets/settings.json) file 
and then pulling them in using ACF's [acf/input/admin_footer hook](https://www.advancedcustomfields.com/resources/acf-input-admin_footer/).

## assets.json
```json
"acf_colors": {
	"red": {
		"base": "#da0201"
	},
	"yellow": {
		"base": "#f9ca32"
	},
	"green": {
		"base": "#338f5d"
	},
	"blue": {
		"base": "#4665b0"
	},
	"black": {
		"base": "#000"
	},
	"gray": {
		"base": "#7e7777"
	},
	"white": {
		"base": "#fff"
	}
},
```

## ACF Package
```php
add_action('acf/input/admin_footer', [$this, 'colorPickerPalette']);

public function colorPickerPalette()
{

	$settings = sht_theme()->getSettings();

	if (empty($settings['acf_colors'])) {
		return;
	}

	$colors = [];

	foreach ($settings['acf_colors'] as $color_key => $color) {
		foreach (array_keys($color) as $variation_key) {
			$colors[] = '"'.$color[$variation_key].'"';
		}
	}

	if (empty($colors)) {
		return;
	}

	printf(
		'<script type="text/javascript">
			(function($) {
				acf.add_filter("color_picker_args", function( args, $field ){
					args.palettes = [%s];
					console.log(args);
					return args;
				});
			})(jQuery);
		</script>',
		implode(',', $colors)
	);
}

```

## Result

![ACF color palette](./colorPickerPalette.jpg)