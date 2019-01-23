### Usage
```
gulp modernizr
```

### Description

Running the `Modernizr` task will search for tests in your script files and generates a script file with the `Modernizr` test.

The task will check all `.js` files in each folder in `.build/assets/scripts/`. If it finds a test in one of those files, it will generate a file into `assets/scripts/modernizr/`, prefixed with the folder name.

### Generated Files

As example, if you use a `Modernizr` test in `.build/assets/scripts/ui/main.js`:

```
if (!Modernizr.objectfit) {
   console.log('Say Hello');
}
```

The following file will be created: `assets/scripts/modernizr/ui-modernizr.min.js`.

The `Modernizr` files for the default `hello-roots` script folders (`admin`, `tinymce`, `ui`) will be enqueued automatically if exist. If you use a custom script folder, you have to enqueue the corresponding `Modernizr` file manually.

### Packages
* [gulp-modernizr](https://www.npmjs.com/package/gulp-modernizr)

### Related
* [Modernizr Docs](https://modernizr.com/docs)
