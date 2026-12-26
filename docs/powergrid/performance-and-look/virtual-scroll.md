---
title: Virtual Scroll
description: Scroll through large PowerGrid tables without pages. Only the rows around the visible ones are rendered.
---

# Virtual Scroll

Replace pagination with continuous scrolling. The scrollbar covers every record, but the page only holds the rows around the visible ones.

Added in PowerGrid 7.6. Use 7.6.1 or later: in 7.6.0, longer content further down the table runs over the next column.

[[toc]]

## When to use it

- The table has thousands of records and users browse or compare rows instead of going to a page number.
- You would otherwise raise the rows per page to hundreds, which makes opening, sorting, and filtering slow in the browser.

Keep [pagination](/powergrid/table-structure/pagination) for small tables, for rows of different heights, and when users share links to a page.

## Enabling Virtual Scroll

Add `PowerGrid::virtualScroll()` in `setUp()`.

```php [app/Livewire/ProductTable.php]
use PowerComponents\LivewirePowerGrid\PowerGridComponent;
use PowerComponents\LivewirePowerGrid\Facades\PowerGrid; // [!code ++]

class ProductTable extends PowerGridComponent
{
    public function setUp(): array
    {
        return [
            PowerGrid::header()->showSearchInput(),
            PowerGrid::virtualScroll(), // [!code ++]
        ];
    }
}
```

The table grows up to 70% of the screen height (`'70vh'`), then scrolls under a fixed header. Pass any CSS length to change it:

```php
PowerGrid::virtualScroll(height: '600px'),
```

This mode needs PowerGrid's JavaScript and `base.css`. If you already [import both](/powergrid/get-started/configure-powergrid#_1-import-javascript-assets), only rebuild your assets after updating the package.

## What stays the same

The rendered rows are an ordinary page, picked from the scroll position. Your `datasource()`, `fields()`, and `columns()` do not change.

- **Datasources:** Eloquent, Query Builder, and Collection work as before.
- **Search and filters:** they apply to every record. Changing them goes back to the first row.
- **Sorting:** it applies to every record and keeps the scroll position.
- **Selection:** ticked rows stay ticked while you scroll. The header checkbox ticks the rendered rows, and the banner then offers to [select every record](/powergrid/table-structure/bulk-actions#selecting-every-page).

In the footer, `showRecordCount()` shows only the total, in any mode. `showPerPage()` and a custom `pagination()` view have no effect, and the page number is not added to the URL.

## Limits

These features change the height of a row or hide the total. Combining one with `virtualScroll()` throws a `LogicException` that names it:

| Feature | Use instead |
| ------- | ----------- |
| [`PowerGrid::detail()`](/powergrid/table-structure/detail-row) | A page or modal opened from a [row button](/powergrid/table-structure/row-buttons) |
| [`PowerGrid::responsive()`](/powergrid/performance-and-look/responsive-layout) | Sideways scrolling, with [sticky columns](/powergrid/table-structure/columns#sticky-columns) |
| [`cursorPagination()`](/powergrid/table-structure/pagination#cursor-pagination) | Remove it |
| [`$groupBy`](/powergrid/table-structure/row-grouping) | [Sorting](/powergrid/data-management/sorting-data) or [tabs](/powergrid/table-structure/tabs) |

Also keep in mind:

- **Every row has the same height.** Cells do not wrap. Shorten long text with [`limit()` and `tooltip()`](/powergrid/table-structure/columns#layout-truncation-styling), and give images a fixed height.
- **Find in page is partial.** The browser's own search (Ctrl/Cmd + F) only sees the rendered rows. Offer the table's [search](/powergrid/data-management/searching-data) instead.
- **Columns can get wider while you scroll,** the first time a longer value shows up. They never shrink.
- **Very fast scrolling shows blank rows** for a moment, until the server answers.
- **Each group of rows is a new query,** with its own `COUNT(*)`. A slow query makes scrolling slow, so add an index to the columns users sort by. In very large tables, rows near the end take longer to load.
- **Rows per request are limited by [`max_per_page`](/powergrid/configuration-options#max-per-page).**

::: warning
If you lower `max_per_page`, keep it at four times the rows visible at once or more. Below that, parts of the screen can stay empty.

From eight times up, the table loads more rows ahead of the scroll, so fast scrolling shows fewer blank rows. The default of `1000` covers 125 visible rows this way.
:::
