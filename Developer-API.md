# Developer API

## Metadata contract

```php
$attachment_id = (int) get_term_meta( $term_id, 'image', true );
```

To assign an existing media attachment programmatically:

```php
update_term_meta( $term_id, 'image', $attachment_id );
```

To remove an assignment without deleting the attachment:

```php
delete_term_meta( $term_id, 'image' );
```

Use a valid image attachment ID and perform the capability and intent checks appropriate to your own interface.

## REST API

The `image` metadata field is available in REST responses for supported term
controllers. Its value is the stored attachment ID, not an image URL:

```json
{
  "id": 7,
  "meta": {
    "image": 123
  }
}
```

Use the returned ID with the WordPress media REST API or an attachment helper
appropriate to the consuming application. Sites that do not want to expose the
field can return `false` from `wp_term_image_show_in_rest`.

## Main class

`WP_Term_Images` extends the bundled `JJJ\WP\Term\Meta\UI` base class. Its relevant public properties include:

- `$version` — current plugin version.
- `$db_version` — internal data-version identifier.
- `$meta_key` — `image`.
- `$taxonomies` — taxonomies selected during initialization.
- `$has_column` — whether list-table columns are registered.
- `$has_fields` — whether add/edit fields are registered.

The image implementation registers its metadata as a single integer value and
opts it into REST responses. The bundled generic base class retains its original
registration defaults for other subclasses.

The plugin instantiates the class during `init`; most integrations should use the metadata contract and documented filters instead of creating another instance.

## Asset handles

- Style: `wp-term-images`
- Script: `wp-term-images`
- Localized JavaScript object: `i10n_WPTermImages`

The media script depends on WordPress's standard media-library APIs.
