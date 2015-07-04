Welcome to the elastiGallery wiki!

This wiki is quite small, and still a W.I.P. so if you really want to contribute, feel free to do so.

## Filters
### elastigallery_render
```php
<?php
/**
 * Filter elastiGallery visual output
 *
 * The $attachments variable is a keyed array of post_id => post_data
 * The $atts variable is exactly what you'd expect, shortcode attributes
 * 
 * @param  string $output      Original HTML output
 * @param  array $attachments  Result from get_posts
 * @param  array $atts         Shortcode attributes
 * @return string              HTML output
 */
function my_render( $output = '', $attachments = array(), $atts = array() ) {
	return $output;
}
add_filter( 'elastigallery_render', 'my_render', 10, 3 );
```