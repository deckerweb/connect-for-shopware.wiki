# Use native Shopware elements in Bricks

[Deutsch](Bricks-Deutsch) · [All guides](English)
**Before you start:** [connect the shop](Setup-English), activate Bricks and open the page with **Edit with Bricks**. The optional Component installer requires Bricks 2.4.2 or newer. Gutenberg works independently of Bricks.

## Insert a product

1. Open the elements panel and search for **Shopware**.
2. Insert **Shopware Product** at the intended location.
3. Select the element in the structure tree and open **Product → Search products**.
4. Search by name or number, then select the family or product.
5. For an exact size/color, choose the complete combination under **Choose variant**.
6. Set content and product styling with the native controls; save and preview the page.

Use **Shopware Product Button** for a standalone link, **Shopware Product Grid** for a dynamic category, and **Shopware Related Products** in a Single template that reads the current article's saved assignments. Select a preview article with assignments to see Related Products in the builder.

## Install optional reusable Components

1. Open WordPress **Settings → Connect for Shopware** with Bricks active.
2. Find the optional Bricks Components section.
3. Select the individual designs or populated starter templates you want and run the installation action. Nothing is installed automatically.
4. Open the Bricks page and insert the installed Component/template.
5. Expand its slot in the structure tree. Select the native Shopware element inside it to choose products or a category.
6. An empty slot needs a native element first; a populated starter already contains it. Save and preview.

Native elements are part of the plugin. Components are optional reusable designs built around those elements. Existing definitions are retained; do not expect an update to overwrite your design. Shared multisite Components are installed on the main site. [Details and permissions](Reference-English#optional-bricks-components).
