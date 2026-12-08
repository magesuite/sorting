# MageSuite_Sorting

## Overview

- Module: `MageSuite_Sorting`
- Namespace: `MageSuite\Sorting`
- Package: `creativestyle/magesuite-sorting`
- GitLab repo: `magesuite/sorting`
- Project: reusable MageSuite module
- Depends on:
  - `Magento_Catalog`: toolbar block, sort-by source models, `Catalog\Model\Config::getAttributesUsedForSortBy()`
- Admin config: no own section; changes the options of `catalog/frontend/default_sort_by` and the category attributes `available_sort_by` / `default_sort_by`
- Docs: Confluence page linked in `README.md`

## Summary

Merges the product listing's "sort by" select and the separate direction arrow into one select whose options carry both field and direction (e.g. "Price - Ascending", "Price - Descending", "Relevance", "Position"). It replaces the sort-by option sources in admin (config and category attributes) with `<field>_direction_<asc|desc>` values, overrides the toolbar block to derive the default direction from those values, and adds a toolbar JS mixin that sets `product_list_order` and `product_list_dir` in one URL change.

## Features

### 1. Sort options with direction (MGP-117)

- Why: shop owners pick a sort order including its direction, and customers get one dropdown instead of select + arrow
- Entry: `Model/Sorting/Options.php`; global `etc/di.xml` around plugins (no sortOrder) `aroundToOptionArray` on `Magento\Catalog\Model\Config\Source\ListSort` and `aroundGetAllOptions` on `Magento\Catalog\Model\Category\Attribute\Source\Sortby`; around plugin `aroundGetAvailableSortByOptions` on `Magento\Catalog\Model\Category` (sortOrder 150)
- Config: `catalog/frontend/default_sort_by`, default `position_direction_asc` (`etc/config.xml`)
- Logic:
  - options: `relevance_direction_desc`, `position_direction_asc/desc`, then asc + desc for every attribute "Used for Sorting in Product Listing"
  - labels are `__("<frontend_label> - Ascending")`, so each attribute needs its own translation key
  - `Category::getAvailableSortByOptions()` returns the category's `available_sort_by` subset, or all options when empty/unknown; the original method is never called
- Gotchas:
  - values stored in `core_config_data` and category attributes use the `_direction_` format; disabling the module leaves values core Magento does not understand
  - the around plugins skip `$proceed`, so other plugins on these methods with a higher sortOrder never run

### 2. Toolbar block override (KRG-2792)

- Entry: preference `Magento\Catalog\Block\Product\ProductList\Toolbar` -> `Block/Product/ProductList/Toolbar.php` (global `etc/di.xml`); after plugin `afterGetAvailableOrders` in `Plugin/Catalog/Block/Product/ProductList/Toolbar/ReplaceAvailableOrders.php` (sortOrder 150)
- Logic:
  - `getAvailableOrders()` always returns the module's options, filtered by `available_sort_by` of `current_category` (or of the store root category, e.g. on search pages); orders set by other blocks (search `relevance`) are discarded
  - `getCurrentOrder()` strips `_direction_*` from identifiers and falls back to the field of `getOrderField()` or the first option; non-string `product_list_order` values fall back to default (KRG-2792: array params caused a 500)
  - `getCurrentDirection()` uses `product_list_dir` if `asc`/`desc`, else the direction part of the default sort identifier
- Gotchas:
  - a preference: the protected properties of the parent toolbar forced the override instead of plugins; other modules type-hint this class (`magesuite-nfz` `Block/Elasticsearch/ProductList.php`)
  - a "relevance" option shows on category pages unless the category limits `available_sort_by`

### 3. Frontend toolbar template and JS mixin

- Entry: `view/frontend/layout/default.xml` sets `MageSuite_Sorting::product/list/toolbar.phtml` on `product_list_toolbar`; that template includes `toolbar/sorter.phtml`; `view/frontend/requirejs-config.js` mixin `web/js/product/list/toolbar.js` on `Magento_Catalog/js/product/list/toolbar`
- Logic:
  - each `<option>` has `value=<field>` and `data-direction=<asc|desc>`; the mixin's `_processSorting` writes both params with one `changeUrl()` call (params equal to their default are removed)
- Gotchas:
  - theme-creativeshop overrides both templates (`src/MageSuite_Sorting/templates/...`) and adds `sorter-in-filters.phtml` via its own layouts; template changes here usually need the theme counterpart too
  - the sorter template echoes `$field`, `$direction` and `$label` without escaping

## Known inaccuracies

- `P2G-1800` (commit "Sortable options") is a client ticket about a "price per 100" switcher; the commit only made `ReplaceAvailableOrders` filter by the category's `available_sort_by`
- Legacy code style (no `strict_types`, no return types, unescaped template output)

## Tests

- None
