This Theme allows the translation of fixed strings using a tool or plugin like Loco Translate. In addition, the Webpack process for Gutenberg Block scripts contain the necessary configuration to allow the translation of fixed strings in the JavaScript files through the same means.

This method isn't used for the remaining front-end JavaScript, but just for the scripts which are loaded in the Editor.

## How does that work?

The Webpack build process uses `wp.i18n` as an external dependency, which ensures that functions like `__()` remain in the generated _blocks.js_ file. The WP CLI command `make-pot` reads all the .js files in the project and builds a JSON file in the languages directory, which the Editor then reads in.

## Important

* Don't save strings generated in this way to the database using the block's `save` function. Otherwise, the content will be saved in whichever language the current user has set, and not necessarily the language which appears on the front-end of the website.
* The process of creating the JSON file is currently manual and requires the use of WP CLI. Future versions of Loco Translate are likely to improve on this process.

## How to proceed

1. Update the POT file so that it contains all of the strings in the Theme. You can do this using Loco Translate (Edit Template), or by using the WP CLI command `wp i18n make-pot ./ languages/sht-de_DE.po` in the root directory of the Theme. (This command creates both the POT file and the indicated PO file at the same time.)
2. Make sure that the PO file is up-to-date. If the PO file contains no translations, no JSON file will be created.
3. Run `wp i18n make-json languages/sht-de_DE.po --no-purge` in the root directory of the Theme. This will generate the file _sht-de_DE-739d784e82179214dfd2a6c345374e30.json_, which is loaded using the `wp_set_script_translations` function in the Gutenberg Package.