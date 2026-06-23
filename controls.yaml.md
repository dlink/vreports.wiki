The controls.yaml configuration file creates filter options for VReport users in 'Customize Report'.

Each control parameter that is given a value creates an SQL WHERE CLAUSE entry

**Simple Example**

```
- name   : email
  filter : o.email like '%{value}%'
```

**Advanced Examples**

```
- name: order_date_min
  display: Ordered on or After
  type: date
  filter: convert_tz(o.created, 'UTC', 'US/Eastern') >= '{value}'
  aliases: o
  # default: 2016-01-01

- name: order_date_max
  display: Ordered on or Before
  type: date
  filter: >
      convert_tz(o.created, 'UTC', 'US/Eastern') <
      adddate('{value}', interval 1 day)
  aliases: o

- name: product_style_no
  filter: p.style_no in ({value})
  type: multiple

- name: has_refund
  type: checkbox
  filter: o.total_refunded is not null

- name: order_status
  type: menu
  menu:
     0: All
     1: canceled
     2: closed
     3: complete
     4: new
     5: processing
  filter: o.state_id = {value}

# when menu option values do not correspond neatly to ingegers

- name: order_state
  type: menu
  menu:
     0: All
     1: complete/new/processing
     2: canceled
     3: closed

     4: complete
     5: new
     6: complete/new/processing/closed
  filter: (({value} = 1 and o.state in ('complete', 'new', 'processing')) or
           ({value} = 2 and o.state = 'canceled') or
           ({value} = 3 and o.state = 'closed') or
           ({value} = 4 and o.state = 'complete') or
           ({value} = 5 and o.state = 'new') or
           ({value} = 6 and o.state in ('complete', 'new', 'processing', 'closed')))
  aliases: o
  default: 6

# no_sum_multi_value_trigger example

- name  : retail_week
  type  : multi_menu
  menu  :
    0:
    202401: 2024-01
    202402: 2024-02
      ...
    202651: 2026-51
    202652: 2026-52
  filter: sd.year_wk in {value}
  no_sum_multi_value_trigger: 1
  aliases: sd
```

## Tree Menus

The `tree` and `multi_tree` control types organize large menus into nested,
collapsible branches.

* `tree` allows one leaf selection.
* `multi_tree` allows multiple leaf selections.
* Branches are labels only and cannot be selected.
* Only leaf entries submit values.
* Menus may have any number of nested levels.
* An empty selection applies no filter; a special `0: All` leaf is not
  required.

A mapping value creates a branch. A scalar value creates a selectable leaf:

```yaml
- name  : retail_week
  type  : multi_tree
  menu  : &retail_week_menu
    2025:
      202501: 2025-01
      202502: 2025-02
      202513: 2025-13
    2026:
      202601: 2026-01
      202602: 2026-02
  filter: sd.year_wk in {value}
  no_sum_multi_value_trigger: 1
  aliases: sd

- name  : start_retail_week
  type  : tree
  menu  : *retail_week_menu
  filter: sd.year_wk >= {value}
  aliases: sd

- name  : end_retail_week
  type  : tree
  menu  : *retail_week_menu
  filter: sd.year_wk <= {value}

  aliases: sd
```

The YAML anchor (`&retail_week_menu`) defines the nested menu once. The alias
(`*retail_week_menu`) reuses it for other controls.

Deeper hierarchies use the same syntax:

```yaml
- name: sub_account
  type: multi_tree
  menu:
    Department Store:
      Macys:
        101: Macys East
        102: Macys West
      Nordstrom:
        201: Nordstrom Full Line
        202: Nordstrom Rack
    Specialty:
      Belk:
        401: Belk
  filter: s.sub_account_id in {value}
  aliases: s
```

For `tree`, `{value}` is the selected leaf value. For `multi_tree`, VReports
formats `{value}` as a parenthesized list, just as it does for `multi_menu`.
Therefore multi-value SQL filters should use `in {value}`, without adding a
second pair of parentheses.

<dl>

<dt>name
<dd>see [[columns.yaml]]

<dt>display
<dd>see [[columns.yaml]]

<dt>type
<dd>string | date | multiple | checkbox | menu | multi_menu | tree | multi_tree | no_op. Determines the type of filter. Default is string.

Multiple allows entry of multiple comma separated values.  Eq.: "0320MR,0320WR,0117MR" as a single input.  It will get converted into an SQL IN CLAUSE


`multi_menu` is the same as `menu`, but allows the user to select more than one value.

`tree` and `multi_tree` use nested menus. Branch nodes are not selectable;
only leaf nodes provide filter values. See Tree Menus above.

See above for more examples.

<dt>menu
<dd>Lists menu options for `menu`, `multi_menu`, `tree`, and `multi_tree` controls. Flat menus use `value: label`. Tree menus use nested mappings, where dictionary values are branches and scalar values are selectable leaves. The default for flat `menu` controls is 0; tree controls default to no selection.

<dt>filter
<dd>An SQL WHERE CLAUSE entry that used {value} as a place order for user input.

<dt>no_sum_trigger
<dd>Positive integer \id\. Turns off summary row values for columns with no_summary_if: \id\ if this filter is given a value.

<dt>no_sum_multi_value_trigger
<dd>Positive integer \id\. Turns off summary row values for columns with no_summary_if: \id\ if this filter has more than one value. It applies to `multi_menu` and `multi_tree` filters. See the examples above and [[columns.yaml]].

<dt>aliases
<dd>see [[columns.yaml]]

</dl>

## See, Also

* [[Documentation]]