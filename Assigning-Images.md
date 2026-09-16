# Assigning Images

## Add a term with an image

On the taxonomy's add form, select **Choose Image**, pick an attachment, and then add the term normally. After WordPress saves the term, the image control resets for the next entry.

## Edit an existing term

The edit form displays the current image preview together with:

- **Choose Image**, which opens the media library and replaces the selection.
- **Remove**, which clears the stored attachment when the term is updated.

![The Image field on the category editor](images/category-editor.png)

## Image selection

The media modal accepts a single image attachment. Selecting an existing item does not duplicate the media file; the plugin stores a reference to its attachment ID.

## Removing an image

Select **Remove**, then save or update the term. The plugin deletes the `image` metadata value without deleting the media-library attachment itself.

## Which taxonomies are supported?

By default, all registered taxonomies with `show_ui` enabled are targeted. That commonly includes categories, tags, and public custom taxonomies with administration screens.

Sites can narrow that discovered list with the
`wp_term_image_allowed_taxonomies` filter. See [Hooks and Filters](Hooks-and-Filters)
for a complete example.
