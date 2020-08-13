It usually makes sense to customise the pre-defined colors in the Gutenberg color pickers
so that they match the Theme colors. This can easily be achieved by adding a set of colors to the 
[settings.json](https://github.com/SayHelloGmbH/hello-roots/blob/master/assets/settings.json) file 
and then pulling them in using the `editor-color-palette` featured in Theme supports.

(For customisation of the ACF color picker, see [[Custom ACF colors]].)

## assets.json

```json
"gutenberg_colors": {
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
	"brown": {
		"dark": "#442815",
		"base": "#dac9a3",
		"light": "#f0e8dc"
	},
	"black": {
		"base": "#000"
	},
	"gray": {
		"xdark": "#222",
		"dark": "#3a3333",
		"base": "#7e7777",
		"light": "#d0cccc",
		"xlight": "#f2f2f2"
	},
	"white": {
		"base": "#fff"
	}
},
```

## Gutenberg Package
```php
add_action('after_setup_theme', [$this, 'colorPalette']);

…

/**
 * Read in the gutenberg_colors array from the settings.json file
 * and add these colors to the Gutenberg color palette
 * @return void
 */
public function colorPalette()
{
	$settings = sht_theme()->getSettings();

	if (isset($settings['gutenberg_colors'])) {
		$colors = [];

		foreach ($settings['gutenberg_colors'] as $color_key => $color) {
			foreach ($color as $variation_key => $variation) {
				$colors[] = [
					'name' => $variation_key === 'base' ? ucfirst($color_key) : implode(' ', [ucfirst($color_key), $variation_key]),
					'slug' => $variation_key === 'base' ? $color_key : implode(' ', [$color_key, $variation_key]),
					'color' => $color[$variation_key]
				];
			}
		}

		if (!empty($colors)) {
			add_theme_support('editor-color-palette', $colors);
			foreach ($colors as $color) {
				$this->colors[sanitize_title($color['slug'])] = $color;
			}
		}
	}
}
```