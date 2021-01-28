If you need to integrate Preact files to the project, the process is relatively simple. In order to allow 
multiple separate compiled scripts to access the Preact framework scripts, we enqueue 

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
* Add `react: 'preactCompat'` and `'react-dom': 'preactCompat'` to the set of `externals` in the `gulpWebpack` pipe configuration. This tells Webpack that when we refer React, we mean Preact. Defining these as external dependencies tells Webpack that we don't need to install the preact dependencies, because they're being linked directly (using the `wp_enqueue_script`) calls above.
* Change the paths in this task file from `${config.assetsBuild}scripts/*` to `${config.assetsBuild}preact/*`.
* Add the new Gulp tasks to _gulpfile.babel.js_.
