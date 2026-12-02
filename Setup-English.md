# Connect your Shopware shop

[Deutsch](Setup-Deutsch) · [All guides](English)
![Connection settings in WordPress](https://raw.githubusercontent.com/deckerweb/connect-for-shopware/main/assets/screenshots/setup-en.png)
*The shop URL is entered in WordPress. The access key stays in wp-config.php; it is not shown in these settings. Neutral demonstration data.*

**You need:** access to the Shopware sales channel, permission to edit WordPress wp-config.php, and a WordPress administrator account. Allow your server administrator to complete step 2 if you do not manage server files.

## 1. Find the sales-channel API key in Shopware

1. Sign in to the **Shopware Administration**.
2. Open **Sales Channels** and select the storefront channel you want WordPress to use.
3. In its settings, scroll to **API access**.
4. Copy the existing **Access key**. If the channel does not yet have one, use the generation control and save the channel.
5. Keep the key for step 2. Use the storefront URL belonging to this same channel in step 4.

Use the sales-channel **Store API** key, not an Admin API integration created under Settings → System → Integrations. Do not regenerate an existing key just to copy it: replacing it can interrupt other connections using it.

[Shopware sales-channel documentation](https://docs.shopware.com/en/shopware-6-en/settings/saleschannel). Labels and layout can differ between Shopware versions.

## 2. Add the key to wp-config.php

1. Back up `wp-config.php` in your WordPress installation. This is a server file, not a post or theme setting.
2. Open the file with your hosting file manager, SFTP or server editor.
3. Find the line `/* That's all, stop editing! Happy publishing. */` near the bottom. Insert the following **above that line**, inside the existing PHP code and before WordPress loads `wp-settings.php`:

```php
// Fictional example. Replace the entire value with your sales-channel key.
define( 'DW_SW_ACCESS_KEY', 'DEMO_ONLY_REPLACE_WITH_YOUR_SALES_CHANNEL_KEY' );
```

4. Replace the invented value between the second pair of quotes with your real key. Keep the quotes and semicolon. Add no second `<?php` opening tag. If `DW_SW_ACCESS_KEY` already exists, edit that definition instead of adding it twice.
5. Save the file and confirm WordPress still opens normally.

**Done:** the key is available to PHP on the server. It is not entered into a block, pasted into plugin settings or sent to site visitors. Keep wp-config.php and its backups private and out of public repositories.

## 3. Install and activate Connect for Shopware

1. Download `connect-for-shopware-1.1.2.zip` from the [1.1.2 release](https://github.com/deckerweb/connect-for-shopware/releases/tag/v1.1.2). Use the plugin ZIP, not GitHub's automatic source archive.
2. In WordPress, open **Plugins → Add New Plugin → Upload Plugin**.
3. Select the ZIP, click **Install Now**, then **Activate Plugin**. If already active, continue to step 4.

## 4. Save the connection in WordPress

1. Open **Settings → Connect for Shopware → Settings**.
2. In **Shopware shop URL**, enter the public storefront address, for example `https://shop.example.org`. This example is fictional: enter your own shop URL, without `/admin` or `/store-api`.
3. Leave **Store API URL (optional)** under **Advanced connection settings** empty for a normal installation. The plugin appends `/store-api` itself.
4. Leave the cache at **30 minutes** to start with.
5. Click **Save Changes**.
6. Under **Connection and diagnostics**, click **Test connection now**.
7. Check the result and reported language, currency and tax display against your intended shop.

**Done:** a successful connection test means you can now search and insert shop content. The key alone is not enough; the matching shop URL must also be saved.

![Connection test and diagnostics](https://raw.githubusercontent.com/deckerweb/connect-for-shopware/main/assets/screenshots/setup-test-en.png)

## 5. Insert your first product

Open a post, add **Shopware Product**, search in the block settings, choose a product and save. Follow [Insert a Gutenberg product](Gutenberg-English) for the illustrated steps.

## If the connection fails

| What you see | What to check |
| --- | --- |
| Key missing | Was the definition saved in the active WordPress installation, before wp-settings.php? |
| Authentication rejected | Does the key belong to this exact sales channel? Was an existing key replaced? |
| No connection | Use the final public HTTPS URL with standard port. Redirects and private/local shop endpoints are not supported. |
| Storefront works, API does not | If the storefront has a language path or another API host, enter the actual complete HTTPS API URL ending in `/store-api` under Advanced connection settings. |
| Unexpected language or currency | The anonymous sales-channel defaults determine the API context; a URL language path alone does not switch it. |

For environment variables, separate secret files and multisite keys, use the [advanced reference](Reference-English#installation-and-connection). The standard setup above needs only wp-config.php.
