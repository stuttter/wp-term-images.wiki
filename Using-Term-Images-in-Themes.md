# Using Term Images in Themes

WP Term Images stores an attachment ID. Theme and plugin code can use WordPress's standard term-meta and attachment functions.

## Render a responsive image

```php
$term_id       = 7;
$attachment_id = (int) get_term_meta( $term_id, 'image', true );

if ( $attachment_id ) {
	echo wp_get_attachment_image(
		$attachment_id,
		'medium',
		false,
		array( 'class' => 'term-image' )
	);
}
```

`wp_get_attachment_image()` is preferred when rendering markup because WordPress supplies responsive `srcset`, dimensions, and escaped attributes.

## Get only the URL

```php
$attachment_id = (int) get_term_meta( $term_id, 'image', true );
$image_url      = wp_get_attachment_image_url( $attachment_id, 'full' );

if ( $image_url ) {
	// Use the URL where raw image markup is not appropriate.
}
```

## Work with the current archive term

```php
$term = get_queried_object();

if ( $term instanceof WP_Term ) {
	$attachment_id = (int) get_term_meta( $term->term_id, 'image', true );
}
```

## Handle missing or deleted attachments

Always test the attachment ID and the result returned by the image function. A term can have no image, and an administrator can delete an attachment from the media library after assigning it.
