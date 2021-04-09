If you need to integrate Preact files to the project, the process is relatively simple. 

In order to allow multiple separate compiled scripts to access the Preact framework scripts, we enqueue the master framework scripts directly. Therefore, the generated JavaScript files are much smaller.

## Enqueue Preact master framework files

Add the following lines to the `registerAssets` function in the Assets Package file. Copy the indicated files 
from a CDN, e.g. [cdnjs.com](https://cdnjs.com/libraries/preact). (Avoid hotlinking the files from the CDN, so that 
there are no privacy concerns regarding the server requests.)

```php
wp_enqueue_script('preact', get_template_directory_uri() . '/assets/plugins/preact/preact.min.js', [], '10.5.12', true);
wp_enqueue_script('preact-hooks', get_template_directory_uri() . '/assets/plugins/preact/preact-hooks.min.js', ['preact'], '10.5.12', true);
wp_enqueue_script('preact-compat', get_template_directory_uri() . '/assets/plugins/preact/preact-compat.min.js', ['preact', 'preact-hooks'], '10.5.12', true);
```

## Gulp Task 

* Duplicate the _.build/gulp/task-scripts.js_ file as _.build/gulp/task-preact.js_.
* Add `react: 'preactCompat'` and `'react-dom': 'preactCompat'` to the set of `externals` in the `gulpWebpack` pipe configuration. This tells Webpack that when we refer React, we mean Preact. 
* Defining these as external dependencies tells Webpack that we don't need to install the preact dependencies, because they're being linked directly (using the `wp_enqueue_script` calls above).
* Change the paths in this task file from `${config.assetsBuild}scripts/*` to `${config.assetsBuild}preact/*`.
* Duplicate the `script` tasks in _gulpfile.babel.js_ and change them to reference the `preact` folder.
* The Gulp task will watch the _.build/assets/preact_ folder for any changes and build the scripts to the _assets/preact_ folder.

Each folder inside _.build/assets/preact_ containing an index.js file will generate its own output file. E.g. _.build/assets/preact/loader/index.js_ will generate _assets/preact/loader.min.js_

## Script loading

Enqueue a loader file in PHP.

```php
wp_enqueue_script(sht_theme()->prefix . '-preact-loader', get_template_directory_uri() . '/assets/preact/loader' . (sht_theme()->debug ? '' : '.min') . '.js', ['preact', 'preact-hooks', 'preact-compat'], filemtime(get_template_directory() . '/assets/preact/loader' . (sht_theme()->debug ? '' : '.min') . '.js'), true);

wp_localize_script(sht_theme()->prefix . '-preact-loader', 'sht_preact_data', [
	'directory_uri' => get_template_directory_uri(),
]);
```

This file will load the individual script files based on whether there is an appropriate HTML element on the current page. This avoids loading a heavy script file on a page where it's not needed. 

### Example content loader/index.js

```javascript
if (document.querySelector('#preact_like')) {
    const like_button_script = document.createElement('script');
    like_button_script.setAttribute('src', sht_preact_data.directory_uri + '/assets/preact/like.min.js');
    document.head.appendChild(like_button_script);
}
```

## Internet Explorer 11

Shudder.

We may need to add polyfills if everything is to work properly in IE11. Luckily, we can use Polyfill.io instead of bloating our code; a service which automatically delivers a polyfill script to the browser containing the polyfills it needs.

* https://polyfill.io/v3/url-builder/