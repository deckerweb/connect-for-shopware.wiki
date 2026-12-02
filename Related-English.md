# Show products related to an article

[Deutsch](Related-Deutsch) · [All guides](English)
![Products alongside editorial content](https://raw.githubusercontent.com/deckerweb/connect-for-shopware/main/assets/screenshots/example-editorial-en.png)
*English frontend example supplied for this guide. Layout and surrounding text belong to the website.*

**Before you start:** [connect the shop](Setup-English). Related products are selected by an editor; the plugin does not infer them from the article text.

## Assign and display products in Gutenberg

1. Edit the post or page.
2. Add **Shopware Related Products** with the **+** inserter.
3. Select the block and open **Block → Related products** in the settings sidebar.
4. Search by product name or number and choose a family or variant. Repeat for each product.
5. Use the up/down arrows to set the order, or **Remove** to remove an assignment.
6. Set the section heading and the display options.
7. Save the article and open the frontend preview.

Alternatively, assign products under **Post/Page → Shopware products** in the document sidebar. The block and document panel use the same article assignments. In the classic editor, use the Shopware products box and save the post.

**Done:** this article supplies its selected products to Related Products. If no products are assigned, there is nothing to display. In a Bricks Single template, use **Shopware Related Products** and choose a preview article with saved assignments; see [Bricks](Bricks-English).

## Find and review existing assignments

1. Open **Settings → Connect for Shopware → Product usage**.
2. Find the article and follow its edit link to change selections.
3. Use **Check saved selections** to check availability. This explicit action contacts the shop; it does not delete or replace assignments.
4. Save changes in the article. Refresh its preview if necessary.

The overview also detects native blocks and stored Bricks selections. Global Component definitions and dynamic runtime values are not expanded. See [the reference](Reference-English#product-usage-and-everyday-tools) for limits and scoped refresh.
