Welcome to the wiki for the Zen Cart _**Printable Price List**_ (aka `PPL`) plugin. v4.0.0 and later provide the plugin's file-set using the Zen Cart [encapsulated](https://docs.zen-cart.com/dev/plugins/encapsulated_plugins/) methods to make installation, updates and removals much easier.

The plugin's `pricelist` page's formatting has been validated with the built-in `responsive_classic` and [ZCA Bootstrap](https://www.zen-cart.com/downloads.php?do=file&id=2191) templates.

v4.0.0 operates _slightly_ differently than previous versions of `PPL`. Instead of using a _totally-separate_ (and styled) pop-up page, the `pricelist` page is now loaded by your site's active template's `common` processing. What this means to you is
- The `pricelist` page's formatting uses the 'base' styling provided by your site's active template.
- You can more easily override `PPL`'s default styling by copying its `.css` files to the site's template's `/css` sub-directory:
  1. `profile-base.css`
  2. `profile-1.css`
  3. `profile-2.css`
  4. `profile-3.css`
