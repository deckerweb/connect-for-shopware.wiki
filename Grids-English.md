# Display a dynamic Shopware product group

[Deutsch](Grids-Deutsch) · [All guides](English)
**Before you start:** [connect the shop](Setup-English). Shopware keeps the group rules; WordPress selects the category exposing the group.

## 1. Prepare the category in Shopware

1. Open **Catalogues → Dynamic product groups** and create or review the desired rules.
2. Open **Catalogues → Categories** and choose the category to expose.
3. Set its product assignment to the dynamic product group and select that group.
4. Activate the category, make it available in the intended sales channel and save.
5. Verify the category's products in the shop.

## 2. Add the grid in WordPress

1. Edit a post/page and insert **Shopware Product Grid**.
2. Select the block and open its settings sidebar.
3. Choose the **Dynamic Shopware category** prepared above.
4. Set the number of products, columns and available Shopware sorting. Empty sorting uses the shop default.
5. Enable pagination and the category shop link if wanted.
6. Save and preview the page. Check the selection against the shop category.

**Done:** Shopware evaluates membership and sorting; WordPress displays its result. Future changes appear after the Connector cache expires and any page/CDN cache refreshes. This is not a scheduled live synchronization.

**Category missing?** Check that it is active, uses a dynamic product group and is accessible through the configured sales channel. Then refresh the Connector cache and reopen the selector. A rule with no matching products produces an empty result.

In Bricks, use the native **Shopware Product Grid** element and choose the same category. See [Bricks](Bricks-English).
