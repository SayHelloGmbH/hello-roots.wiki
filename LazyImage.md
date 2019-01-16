The `LazyImage` class creates images in a range of resolutions and loads the appropriate one for the current screen resolution using `srcset` and JavaScript (for lazy loading).

It automatically generates all of the necessary images on the first page request, if they don't already exist, so make sure that you view the page before publishing it for the first time.

## Usage

You can pass an ID or (e.g.) an ACF Image Object (array) as the first constructor argument when initialising the LazyImage object. 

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