# Troubleshooting and FAQ

## Why do I not see the Image field?

Confirm that:

1. WP Term Images is active.
2. The taxonomy has `show_ui` enabled.
3. You are using the standard WordPress taxonomy administration screen.
4. Your account can manage terms in that taxonomy.

A site can also restrict targeted taxonomies through `wp_term_image_get_taxonomies`.

## Why does the media modal not open?

Check the browser console for a JavaScript error and confirm that WordPress's media scripts are available. The plugin uses the standard `wp.media` modal and its `wp-term-images` script handle.

## Why is the image missing on the front end?

The plugin manages term metadata and administration UI; it does not automatically change theme templates. Retrieve the `image` term meta and render the attachment in your theme or integration. See [Using Term Images in Themes](Using-Term-Images-in-Themes).

## Does it create database tables?

No. Assignments are stored in WordPress's term metadata table.

## Does removing an assignment delete the media item?

No. It removes the term-meta reference only. The attachment remains in the media library.

## What if an attachment was deleted?

The stored ID may no longer resolve to image data. Front-end code should handle a false or empty return value from WordPress attachment functions. Choose a new image or remove the stale assignment in the term editor.

## Where should I report a problem?

- General support: [WordPress.org support forum](https://wordpress.org/support/plugin/wp-term-images/)
- Reproducible bugs and development: [GitHub issues](https://github.com/stuttter/wp-term-images/issues)

Include the taxonomy name, WordPress and PHP versions, reproduction steps, and any browser-console error.
