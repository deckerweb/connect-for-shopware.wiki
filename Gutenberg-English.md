# Insert a Shopware product in Gutenberg

[Deutsch](Gutenberg-Deutsch) · [All guides](English)
![Product search in the Gutenberg block settings](https://raw.githubusercontent.com/deckerweb/connect-for-shopware/main/assets/screenshots/gutenberg-search-en.png)
*Select the block, then search in its Product panel. Neutral demonstration product; screenshots show version 1.1.2.*

**Before you start:** complete [Connect your shop](Setup-English). You need permission to edit the post.

## 1. Add the product block

1. Open **Posts → Add New Post**, or edit an existing post or page.
2. Click **+** where the product should appear.
3. Search for **Shopware** and choose **Shopware Product**.
4. Select the inserted block. If the right settings sidebar is hidden, open the editor's **Settings** and choose the **Block** tab.

## 2. Search and choose

1. In the **Product** panel, enter a name or product number in **Search products**. An empty field does not list the whole catalog.
2. Use **Previous results / Next results** if necessary.
3. Click **Select product family** for a family, or **Select product / variant** for an individual product.
4. For a particular size/color, click **Choose variant**, then select the complete combination from the results.

**Family or variant?** Use a family for a general recommendation; its price may be marked “from”. Use a concrete variant when your text refers to an exact size or color. Prices are supplied by Shopware, never calculated in WordPress.

## 3. Set the display

![Selected product and display settings](https://raw.githubusercontent.com/deckerweb/connect-for-shopware/main/assets/screenshots/gutenberg-product-en.png)
*The selected product appears in the editor. Its display controls do not change the shop product.*

1. Open **Product display** and choose a preset, or turn the individual fields on/off.
2. Under **Product information position**, choose left, right or below the image.
3. Under **Images**, choose **Cover image** or **Product gallery**. A gallery requires additional media from the sales channel.
4. Enable **Text** if wanted. Under **Text source**, choose **Description**, **SEO summary** or **Custom text**, then enter your own text when selected.
5. Enable **Schaltfläche** and choose **Product link style → Button** for a button, or **Text link**. Set **Button text** and **Open product link in → Current tab / New tab**. Leave the custom URL empty to use the product's shop address.
6. Enable **Product details tabs** and the individual description, data-sheet or manufacturer tabs if required. They depend on data supplied by the shop.

## 4. Save and check the frontend

1. Click **Save / Publish / Update**, as offered by your editor.
2. Open the post preview or public page.
3. Check the image, variant, price, tax note and product link. Follow the link to confirm the intended shop product.
4. To change products later, select the block and search again. **Refresh this selection** reloads this selection; separate page/CDN caches may still need clearing.

**Done:** a shop product is embedded in your editorial content. You do not create or maintain a second WordPress product.

## Which block should I use?

| Block | Use it for |
| --- | --- |
| Shopware Product | One product card or detailed product presentation. |
| Shopware Product Button | A standalone link/button to one shop product. |
| Shopware Related Products | Several products assigned to this article; [assignment steps](Related-English). |
| Shopware Product Grid | Products from a dynamic Shopware category; [grid steps](Grids-English). |

If a block is empty, check its selection first, then the saved connection. A missing gallery or tab can mean the sales channel does not supply that content. Theme styles affect the final appearance; see [frontend examples](Examples-English).
