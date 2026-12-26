---
title: Bulk Actions
description: Let a front-end that reads the JSON envelope select rows, on one page or on all of them, and run an action on the selection.
---

# Bulk Actions

[[toc]]

Describe the buttons in PHP, send the selected keys from your front-end, and get the selected rows back as a query. Added in Turbine 0.18.

::: info Using Livewire?
This page is for front-ends that read the JSON envelope, such as React or Vue. PowerGrid tables have their own [Bulk Actions](/powergrid/table-structure/bulk-actions).
:::

## Describe the Buttons

Return the buttons from `bulkActions()`. To keep some rows out of the selection, add a `RuleCheckbox` in `actionRules()`.

```php [app/Grids/UsersGrid.php]
use App\Models\User;
use Illuminate\Support\Facades\Gate;
use PowerComponents\Turbine\{Button, GridDefinition};
use PowerComponents\Turbine\Components\Rules\RuleCheckbox;

class UsersGrid extends GridDefinition
{
    // datasource(), fields(), columns()...

    public function bulkActions(): array // [!code ++:9]
    {
        return [
            Button::add('delete')
                ->slot('Delete')
                ->confirm('Delete the selected users?')
                ->can(fn () => Gate::allows('delete-users')),
        ];
    }

    public function actionRules(object $row): array // [!code ++:8]
    {
        return [
            (new RuleCheckbox())
                ->when(fn (User $user) => $user->is_admin)
                ->disable(),
        ];
    }
}
```

With the fluent builder, pass the same list to `->bulkActions([...])`.

A `can()` closure gets no argument here, because the button belongs to no row.

## In the Envelope

```json [GridResponse]
{
  "bulkActions": [
    {
      "id": "delete",
      "label": "Delete",
      "icon": null,
      "tag": "button",
      "visible": true,
      "disabled": false,
      "attributes": [],
      "confirm": { "message": "Delete the selected users?", "prompt": null }
    }
  ],
  "unselectable": [1]
}
```

| Key | Content |
| --- | --- |
| `bulkActions` | The buttons this user may run, described like the [row actions](/turbine/actions-and-rules#resolved-actiondescriptor). Left out when there are none. |
| `bulkActions[].confirm` | The question to ask before running the action, or `null`. `prompt` is the text the user must type, set by `confirmPrompt()`. |
| `unselectable` | Keys of the rows on this page whose checkbox a rule hides or disables. Left out when the grid has no bulk actions or no checkbox rules, so read a missing key as an empty list. |

## Send the Selection

Send the keys in `selected`, inside the key of the grid (`turbine` by default):

| `selected` | Rows |
| --- | --- |
| `[1, 2]` | Those two, even if the current search hides them |
| `['*']` | Every row that the search and the filters match, on all pages |
| `['*', 3]` | The same, without row 3 |

```js
import { router } from '@inertiajs/react' // or '@inertiajs/vue3'

router.delete('/users', {
  data: {
    turbine: {
      selected: ['*', 3],
      search: grid.meta.search,
      filters: grid.meta.filters,
      filterBuilder: grid.meta.filterBuilder,
    },
  },
})
```

::: danger Send the search and the filters with `*`
`*` stands for what the search and the filters **of the same request** match. Without them, it covers every row of the datasource: a delete would remove rows the user never saw.

For the same reason, clear a `*` selection when the user changes the search or a filter.
:::

## Run the Action

`selectedQuery()` returns the selected rows as an Eloquent or Query Builder query, without sorting or pagination.

```php [routes/web.php]
use App\Grids\UsersGrid;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\{Gate, Route};

Route::delete('/users', function (Request $request) {
    Gate::authorize('delete-users');

    (new UsersGrid())->selectedQuery($request)->delete();

    return back();
});
```

::: warning
`can()` only leaves the button out of the envelope. Anyone can still send the request, so authorize the action in the route or controller too.
:::

- It never reaches a row outside `datasource()`, nor one that a checkbox rule blocks, whatever keys the request sends.
- Without a selection, it matches no row.
- For a grid read with another request key, pass it: `selectedQuery($request, 'customers')`.
- With the fluent builder, call `->fromRequest($request)->selectedQuery()`.
- `delete()` and `update()` on a query do not fire model events. When you need them, load the models: `->get()->each->delete()`.

## Limits

- **The datasource must be a query.** Eloquent and Query Builder work, also with a `UNION`: each row is changed in the table it came from. Collections, arrays, and Scout throw a `LogicException`.
- **`HAVING` throws a `LogicException`.** Laravel ignores it in a `delete()`, which would then remove rows the user did not select.
- **`actionRules()` makes it slower.** The rules are PHP, so `selectedQuery()` first reads every selected row to find the blocked ones. With `*`, that is every matching row.
