This Theme allows the translation of fixed strings using a tool or plugin like Loco Translate. In addition, the Webpack process for Gutenberg Block scripts contain the necessary configuration to allow the translation of fixed strings in the JavaScript files through the same means.

This method isn't used for the remaining front-end JavaScript, but just for the scripts which are loaded in the Editor.

## How does that work?

The Webpack build process uses `wp.i18n` as an external dependency, which ensures that functions like `__()` remain in the generated _blocks.js_ file. The WP CLI command `make-pot` reads all the (compiled) .js files in the project and builds a JSON file in the languages directory, which the Editor then loads.

## Important

* Don't save strings generated in this way to the database using the block's `save` function. Otherwise, the content will be saved in whichever language the current user has set, and not necessarily the language which appears on the front-end of the website.
* The process of creating the JSON file is currently manual and requires the use of WP CLI. Future versions of Loco Translate are likely to improve on this process.

## How to proceed

1. Create a **POT** file using the WP CLI command `wp i18n make-pot . languages/sht.pot --domain=sht --package-name=sht`. <s>_Loco Translate currently doesn't support translation strings from JavaScript files directly, so don't create, edit or update the POT file in Loco Translate._</s> The Loco Translate [instructions](https://localise.biz/wordpress/plugin/manual/settings) indicate that this is now supported in a beta mode. Ensure that the file extension .js is included in the _Scan JavaScript files with extensions_ setting.
2. Create a **PO** file using the WP CLI command `wp i18n make-pot . languages/sht-de_DE_formal.po --domain=sht --package-name=sht`. Use the correct language code for the project.
3. Translate the strings and save the PO file. If the PO file contains no translations, no JSON file will be created in the next step.
4. Run `wp i18n make-json languages/sht-de_DE_formal.po --no-purge` in the root directory of the Theme. This will generate the file _sht-de_DE-739d784e82179214dfd2a6c345374e30.json_, which is loaded using the `wp_set_script_translations` function in the Gutenberg Package.

## Helpful links

* [Gutenberg Blöcke übersetzen](https://krautpress.de/2020/gutenberg-bloecke-uebersetzen/)
* [Webpack dependency extraction plugin](https://github.com/WordPress/gutenberg/tree/master/packages/dependency-extraction-webpack-plugin) - recommended by Pascal Birchler, for future implementation.
* [“Uncaught Error: Maximum function nesting level of '256' reached, aborting”](https://github.com/markhowellsmead/helpers/wiki/Gutenberg#error-with-wp-i18n-make-pot)