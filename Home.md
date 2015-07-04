# elastiGallery Wiki
This wiki is quite small, and still a W.I.P. so if you really want to contribute, feel free to do so.  Currently there are a few filters available so you can customize the gallery how you see fit.  If you believe there should be another filter, or even an action, let me know and I'll be glad to go over it with you.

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
 * @see Elastigallery::gallery_filter() for an example.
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
### elastigallery_padded_posts_query
```php
<?php
/**
 * Filter query arguments, can add meta queries and tons more
 * @param  array  $query_args Query arguments to override
 * @return array              Modified Query Arguments
 */
function eg_query( $query_args = array() ) {
	
	// Will override padding number in options panel.
	$num_posts = 10; 

	// Must have a function_exists check, just in case you disable the plugin :D
	// If you want to ignore the option, you can remove this conditional statement
	if ( function_exists( 'elastigallery_get_option' ) ) {
		$num_posts = absint( elastigallery_get_option( 'num_posts' ) );
	}

	$my_query_args = array(
		'post_type'              => 'post', // Great place to change your post type.
		'no_found_rows'          => true,
		'post_status'            => 'publish',
		'posts_per_page'         => $num_posts,
		'nopaging'               => true,
		'ignore_sticky_posts'    => true,
	);

	return $my_query_args;
}
add_filter( 'elastigallery_padded_posts_query', 'eg_query' );
```