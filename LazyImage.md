The `LazyImage` class creates images in a range of resolutions and loads the appropriate one for the current screen resolution using `srcset` and JavaScript (for lazy loading). JavaScript automatically adjusts and updates the `sizes` attribute when the window is resized, so that the correct image for the current screen size is loaded.

It automatically generates all of the necessary images on the first page request, if they don't already exist, so make sure that you view the page before publishing it for the first time.

## Generated HTML

If you want a complete HTML snippet including responsive background images, use `$image = $image_object->get_image(true);` (passing `true` as an attribute) in the examples below.

```html
<figure class="lazyimage" style="background-color: transparent">
	<img class="lazyimage__preview" src="https://www.example.hello/wp-content/uploads/2019/01/DSC05622-30x16-q30.jpg" scale="0">
	<img width="568" height="309" alt="" class="lazyimage__image lazyautosizes lazyimage__image--lazyloaded" 
		data-sizes="auto" 
		src="https://www.example.hello/wp-content/uploads/2019/01/DSC05622-30x16-q30.jpg" 
		data-srcset="https://www.example.hello/wp-content/uploads/2019/01/DSC05622-568x309.jpg 568w, https://www.example.hello/wp-content/uploads/2019/01/DSC05622-320x174.jpg 320w, https://www.example.hello/wp-content/uploads/2019/01/DSC05622-160x87.jpg 160w"
		scale="0"
		sizes="568px"
		srcset="https://www.example.hello/wp-content/uploads/2019/01/DSC05622-568x309.jpg 568w, https://www.example.hello/wp-content/uploads/2019/01/DSC05622-320x174.jpg 320w, https://www.example.hello/wp-content/uploads/2019/01/DSC05622-160x87.jpg 160w">
	<noscript>
		<img width='568' height='309' alt='' src='https://www.example.hello/wp-content/uploads/2019/01/DSC05622-568x309.jpg' srcset='https://www.example.hello/wp-content/uploads/2019/01/DSC05622-568x309.jpg 568w, https://www.example.hello/wp-content/uploads/2019/01/DSC05622-320x174.jpg 320w, https://www.example.hello/wp-content/uploads/2019/01/DSC05622-160x87.jpg 160w'/>
	</noscript>
</figure>
```

## Usage

You can pass an ID or (e.g.) an ACF Image Object (`array`) as the first constructor argument when initialising the LazyImage object.

## With a Post Attachment

```php
if ($image_id = get_post_thumbnail_id( $attachment_id )) {
	$image_object = new SayHello\Theme\Vendor\LazyImage($image_id, 'medium');
	$image = $image_object->get_image();
	echo $image;
}
```

## With an ACF field

```php
if ($acf_image = get_field('image', $post_id) {
	$image_object = new SayHello\Theme\Vendor\LazyImage($acf_image, 'medium');
	$image = $image_object->get_image();
	echo $image;
}
```

## Defining sizes for your Theme

**The default `srcset` will contain all available default image sizes. Using `LazyImage` will add more sizes. Therefore, set the standard `post_thumbnail`, `medium` and `large` sizes before adding your custom sizes.**

* Customize the `ls_sizes` array using [the `lazy_sizes_size` filter](https://github.com/SayHelloGmbH/hello-roots/blob/master/src/Vendor/LazyImage.php#L41). This determines which breakpoint sizes are used by the script to generate images.
* The key of each entry is not used by the script and is purely used for ease of reference during development.
* Calling the image script using e.g. `window` will refer to the size defined by `add_image_size` and generate images for each breakpoint defined in the `ls_sizes` array using the appropriate aspect ratio. The size you call **must** be available as a [registered image size](https://developer.wordpress.org/reference/functions/add_image_size/). If it's a custom size, make sure it's defined using `add_image_size`. If you're not sure which sizes already exist, dump the result of [`get_intermediate_image_sizes()`](https://codex.wordpress.org/Function_Reference/get_intermediate_image_sizes).
* If you need to have access to a version of the image which has been cropped (e.g. `panorama` in 3:1 format), use `add_image_size('panorama', 1440, 480, true);` and then call the script using the `panorama` key. Add the 1440px size to the `ls_sizes` array so that this size is available to the generated `srcset`. (And, if you're using the code through our Gutenberg React script, in the REST API response.)

### Beware retina screens!

If an image isn't available at the precise size of the element, the browser will attempt to load the next largest size. E.g. if there is no image available at 1440px, a 1600px image will be loaded.

**However**, if the visitor is looking at the site using a retina-capable screen (2x or 3x resolution), the browser will attempt to find and use an image at 2880px. If it doesn't find one, then the browser will load the next largest size of that image. This is often the original JPG in full resolution, so if the original is 6000px wide, that's the file it will load!

Using the `panorama` example, we therefore recommend defining sizes in the `ls_sizes` array for both 1x **and** 2x resolution. (1400px and 2880px.)