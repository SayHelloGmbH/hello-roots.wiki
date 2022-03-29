Full-site editing was introduced to WordPress in version 5.9 on 25th January 2022. Hello Roots was updated 
in advance to prepare for the new version, and several changes were made. One of the main changes was the 
introduction of full support for theme.json; the control file in which many settings are now added and controlled.

The documentation for Full-Site-Editing are in the project's [README file](https://github.com/SayHelloGmbH/hello-roots#full-site-editing).

## Templates

WordPress Themes with Full-Site-Editing activated now rely on [HTML templates and template parts](https://fullsiteediting.com/lessons/templates-and-template-parts/) instead of PHP templates. Every 
element on a website page is now a block; from a simple [copyright block](https://wordpress.org/plugins/copyright-block/) 
to the much more advanced [query block](https://wordpress.org/support/article/query-loop-block/) delivered by WordPress Core.

Hello Roots delivers a standard set of [templates](https://github.com/SayHelloGmbH/hello-roots/tree/master/templates) and [template parts](https://github.com/SayHelloGmbH/hello-roots/tree/master/parts) for the most common requirements. This can be (and 
should be) modified to suit the project and theme.

## theme.json

Much of the functionality in the block editor, as well as some site-wide settings like colours and fonts, are 
controlled through the theme.json file in the Theme root folder. The Hello Roots implementation is based on version 2 
of the WordPress Core tech.; see [fullsiteediting.com](https://fullsiteediting.com/lessons/creating-theme-json/) for a walk-through 
of how to use theme.json and [the block editor how-to guide](https://developer.wordpress.org/block-editor/how-to-guides/themes/theme-json/) 
for the official documentation.

## HTML structure

    .wp-site-blocks
      .c-masthead
      .c-main
        .c-article__header
        .c-article__content
      .c-footer

### Template parts

By default, WordPress wraps full-site-editing template parts with a `div`. The [code in the Theme](https://github.com/SayHelloGmbH/hello-roots/blob/master/src/Block/TemplatePart.php#L27) removes this element, in order to maintain a clean HTML structure. If a template part needs to contain a wrapper with a specific class name, this should be applied using a group block inside the template part file. (e.g. the [masthead](https://github.com/SayHelloGmbH/hello-roots/blob/master/parts/header.html).)