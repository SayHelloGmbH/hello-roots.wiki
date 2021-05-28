This Theme allows the translation of fixed strings using a tool or plugin like Loco Translate. In addition, the Webpack process for Gutenberg Block scripts contain the necessary configuration to allow the translation of fixed strings in the JavaScript files through the same means.

## Loco Translate

Using the plugin [Loco Translate](https://wordpress.org/plugins/loco-translate/) is by far the easiest way to create and maintain translations. You can use the plugin to update the existing translation template (.pot) file, or create and maintain new translation files. Creating a new .po language file will automatically create the new .mo (machine-readable) translation file. 

## Translations in JavaScript

Add the suffix entry `js min.js` to the Loco Translate settings. When you save a .po language file through the Loco Translate interface, this will then create the JSON files which allow the translations to work in JavaScript. These JSON files are then loaded on the frontend of the website using the `wp_set_script_translations` function in the Gutenberg Package.

## Important

Don't save strings generated in this way to the database using the block's `save` function. Otherwise, the content will be saved in whichever language the current user has set, and not necessarily the language which appears on the front-end of the website.

## Helpful links

* [Gutenberg Blöcke übersetzen](https://krautpress.de/2020/gutenberg-bloecke-uebersetzen/)
* [Webpack dependency extraction plugin](https://github.com/WordPress/gutenberg/tree/master/packages/dependency-extraction-webpack-plugin) - recommended by Pascal Birchler, for future implementation.
* [“Uncaught Error: Maximum function nesting level of '256' reached, aborting”](https://github.com/markhowellsmead/helpers/wiki/Gutenberg#error-with-wp-i18n-make-pot)