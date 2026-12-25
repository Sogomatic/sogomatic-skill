# Lists

A list is a table that belongs to a workspace: employees, products, branches,
suppliers. Fields read from it, so the customer updates a table and not the
form.

Use a list when there are more than about 20 options, when they change, when
several flows share them, or when one choice should bring other details with it.
For a few fixed options, use `Radio` or `Select`.

## The two list fields

- **`DynamicDropdown`**: the person chooses from the values of a column. It has a
  search, and repeated values appear once.
- **`CSVValue`**: fills itself with a value from the list, usually filtered by a
  dropdown. The person can't change it.

Both take `listId`, `column` and an optional `filterFieldId`.

## Choosing one thing, getting the rest

List "Employees":

| name | department | manager_email |
|---|---|---|
| Dana Levi | Sales | sales.manager@example.com |

1. `DynamicDropdown` `employee_name`, column `name`.
2. `CSVValue` `department`, column `department`, filtered by `employee_name`.
3. `CSVValue` `manager_email`, column `manager_email`, filtered by
   `employee_name`, `inputMode` `Hidden`.
4. A rule emails the approval step to `["manager_email"]`.

The employee chooses their name, and the request reaches the right manager.

## Dependent dropdowns

City, then street, then building: three `DynamicDropdown`s on one list, each
filtered by the one before. Every level is narrowed by **all** the levels above
it, as long as they use the same list.

## Rules

- `filterFieldId` is the field's **id**, not its name. Create the first field,
  take its id from the answer, then create the fields it filters.
- The filter field must be in the **same step**, and be a list field whose
  `column` exists in this list.
- A filtered dropdown is empty until the filter field is answered. Put them in
  order.
- `CSVValue` takes the **first** match. If names can repeat, choose by something
  unique, or make a column such as "Dana Levi (1042)".
- Values are matched exactly. Clean up double spaces and different spellings.
- All values are text. Write numbers without commas or signs (`1250`, not
  `1,250 ₪`), so that `Calc` works, and format them when showing them.
- In column names, a dot becomes `_`. Up to 100 columns and 5000 rows.
- The list must be in a workspace of the same account that the user can edit.

**Privacy:** treat a list that a public form uses as public information. Keep
salaries, ID numbers, passwords and other private details out of it, and say so
if the user asks for them.

## Changing a list

`add_list_row` and `update_list_cell` for small changes. `update_list` with rows
replaces **everything**, so read the whole list first and ask. Renaming a column
breaks the fields that use it.
