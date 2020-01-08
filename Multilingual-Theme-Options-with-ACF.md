If you are using Theme Options in a multilingual environment through a plugin like Polylang, you'll need to ensure that the option values are saved and fetched with an appropriate language prefix. (`sht-de-my-option` instead of `sht-my-option`.)

## With Polylang

Add the following code to the `acf_add_local_field_group` function in the [ThemeOptions Package](https://github.com/SayHelloGmbH/hello-roots/blob/master/src/Package/ThemeOptions.php).

    if (function_exists('pll_current_language')) {
        $prefix .= '-'.pll_current_language();
    }

Add the following logic to the `get` function in the [ThemeOptions Package](https://github.com/SayHelloGmbH/hello-roots/blob/master/src/Package/ThemeOptions.php). Passing a field key like `sht-my-option` to the function will automatically return the value of (e.g.) `sht-de-my-option` or `sht-en-my-option`, according to the current language.

    if (function_exists('pll_current_language')) {
        $key = preg_replace('~^('.sht_theme()->prefix.'-)~', '$1'.pll_current_language().'-', $key);
    }
