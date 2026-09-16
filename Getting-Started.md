# Getting Started

## Install from WordPress.org

1. Open **Plugins → Add Plugin**.
2. Search for **WP Term Images**.
3. Select **Install Now**, then **Activate**.

There is no settings screen. The image interface appears automatically for taxonomies that expose a WordPress administration UI.

## Assign your first image

1. Open a taxonomy screen such as **Posts → Categories**.
2. Add a new term or edit an existing term.
3. Find the **Image** field.
4. Select **Choose Image**.
5. Select or upload an image in the WordPress media library.
6. Select **Set as image**.
7. Save the term.

![Editing the image assigned to a category](images/category-editor.png)

The selected attachment appears in the taxonomy list's **Image** column.

## Storage model

The plugin stores the media attachment ID as term metadata:

- Object type: `term`
- Metadata key: `image`
- Metadata value: WordPress attachment ID

It does not create or alter database tables.
