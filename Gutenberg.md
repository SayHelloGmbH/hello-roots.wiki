This Theme supports the WordPress Gutenberg Editor and comes with a pre-defined set of customisable features and functions.

## Theme colours

You can customize the colour palette in the editor using the following code. It loads the colours defined in the _gutenberg_colors_ array in _assets/settings.json_ and makes them available as a colour palette in the editor.

Run this using the `after_setup_theme` hook from within the **Gutenberg** Package.

```php
/**
 * Read in the gutenberg_colors array from the settings.json file
 * and add these colors to the Gutenberg color palette
 * @return void
 */
public function colorPalette()
{
	add_theme_support('disable-custom-colors');

	$path = trailingslashit(get_template_directory()) . 'assets/settings.json';
	if (!is_file($path)) {
		return false;
	}

	$settings = file_get_contents($path);

	if (is_string($settings) && !empty($settings)) {
		$settings = json_decode($settings, true);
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
			}
		}
	}
}
```