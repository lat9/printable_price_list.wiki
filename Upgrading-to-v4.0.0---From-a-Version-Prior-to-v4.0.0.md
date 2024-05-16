v4.0.0 of _**Printable Price List**_ (aka `PPL`) is now a Zen Cart [encapsulated](https://docs.zen-cart.com/dev/plugins/encapsulated_plugins/) plugin, making it easier to install, update or remove ... **but** if your store has installed a version _prior to v4.0.0_, there are some files that must be removed or modified _**prior to**_ installation of v4.0.0 or later.

_**Note**_: Your site's configuration settings from the previous version are not affected when you upgrade to v4.0.0!

## Files to Remove
1. /includes/extra_definitions/pricelist_filenames.php
2. /includes/languages/dutch/pricelist.php
3. /includes/languages/dutch/extra_definitions/printable_pricelist_extra_definitions.php
4. /includes/languages/english/pricelist.php
5. /includes/languages/english/extra_definitions/printable_pricelist_extra_definitions.php
6. /includes/modules/pages/pricelist/header_php.php
7. /includes/templates/template_default/pricelist/html_header.php
8. /includes/templates/template_default/pricelist/tpl_box_default.php
9. /includes/templates/template_default/pricelist/tpl_main_page.php
10. /YOUR_ADMIN/includes/auto_loaders/config.printable_price_list_admin.php, if present.
11. /YOUR_ADMIN/includes/functions/extra_functions/init_price_list_admin.php, if present.
12. /YOUR_ADMIN/includes/init_includes/init_price_list_admin.php, if present.
13. /YOUR_ADMIN/includes/languages/english/extra_definitions/printable_pricelist_menu_definitions.php

## Information Sidebox Changes
Versions of `PPL` prior to v4.0.0 required that you provide a hand-edit to `/includes/modules/sideboxes/YOUR_TEMPLATE/information.php`. If your site has incorporated this change, it must be removed or multiple links will be displayed.  Locate the following code fragment in this file and remove it:
```php
//-bof-printable_pricelist-lat9  *** 1 of 1 ***
  if (defined('PL_SHOW_INFO_LINK') && PL_SHOW_INFO_LINK === 'true') {
    $information[] = '<a href="' . zen_href_link(FILENAME_PRICELIST) . '" target="_blank">' . BOX_HEADING_PRICELIST . '</a>';
  }
//-eof-printable_pricelist-lat9  *** 1 of 1 ***
```

Once that change from the previous `PPL` version has been removed, a notification must be added to enable the plugin to insert its link into the sidebox. See the [Notification Required for "Information" Sidebox Link](Notification-Required-for-"Information"-Sidebox-Link) article in this wiki for details.

## CSS Customizations
_If you have made changes_, either to the `template_default` or `YOUR_TEMPLATE` version of the following CSS files, they too can be carried over on the upgrade. You will need to copy those changed files to a different location, though, as identified in the following table.

| Existing File | New Location/Name |
| ----- | ----- |
| `/includes/templates/{template}/pricelist/profile-1.css` | `/includes/templates/YOUR_TEMPLATE/css/profile-1.css` |
| `/includes/templates/{template}/pricelist/profile-2.css` | `/includes/templates/YOUR_TEMPLATE/css/profile-2.css` |
| `/includes/templates/{template}/pricelist/profile-3.css` | `/includes/templates/YOUR_TEMPLATE/css/profile-3.css` |
| `/includes/templates/{template}/pricelist/stylesheet.css` | `/includes/templates/YOUR_TEMPLATE/css/profile-base.css` |

**Note**: If you have not made changes to any of the above files, they can be safely removed.