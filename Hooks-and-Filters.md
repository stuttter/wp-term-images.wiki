# Hooks and Filters

## `wp_term_image_get_taxonomies`

Filters the arguments passed to `get_taxonomies()` when WP Term Images determines which taxonomies to enhance.

Default:

```php
array( 'show_ui' => true )
```

Example: restrict the interface to public taxonomies that also expose an administration UI.

```php
add_filter( 'wp_term_image_get_taxonomies', function ( $args ) {
	return array(
		'public'  => true,
		'show_ui' => true,
	);
} );
```

Add the filter before the plugin's late `init` initialization runs.

## `wp_term_image_allowed_taxonomies`

Filters the taxonomy names after discovery. Use this when the discovery query
is correct but only selected taxonomies should receive the image fields,
columns, Quick Edit controls, and metadata registration.

```php
add_filter( 'wp_term_image_allowed_taxonomies', function ( $taxonomies ) {
	return array_intersect( $taxonomies, array( 'category', 'post_tag' ) );
} );
```

Returning an empty array disables the interface and metadata registration for
that request.

## `wp_term_image_show_in_rest`

Filters whether the `image` attachment ID is exposed in WordPress REST API term
responses. REST exposure is enabled by default.

```php
add_filter( 'wp_term_image_show_in_rest', '__return_false' );
```

Add this filter before metadata registration runs on `init`.

## `wp_fancy_term_image`

Filters the base UI class's `fancy` state for image metadata. The current WP Term Images interface always uses its media-library controls, so changing this value does not replace or suppress the rendered field by itself. It is retained as part of the shared term-meta UI contract.

```php
add_filter( 'wp_fancy_term_image', '__return_false' );
```

For front-end output, use WordPress's normal `get_term_meta()` and attachment APIs; no plugin-specific rendering hook is required.
