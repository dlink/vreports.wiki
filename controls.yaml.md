The controls.yaml configuration file creates filter options for VReport users in 'Customize Report'. 

Each control parameter that is given a value creates an SQL WHERE CLAUSE entry

**Simple Example**

```
- name   : email
  filter : o.email like '%{value}%'
```

**Advance Examples**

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

# multi_value_trigger example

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
  multi_value_trigger: 1
  aliases: sd
```

<dl>

<dt>name
<dd>see [[columns.yaml]]

<dt>display
<dd>see [[columns.yaml]]

<dt>type
<dd>string | date | multiple | checkbox | { menu | multi_value} | no_op. Determine the type of filter. Default is string.  

Multiple allows entry of multiple comma separated values.  Eq.: "0320MR,0320WR,0117MR" as a single input.  It will get converted into an SQL IN CLAUSE

multi_value is the same as menu, but allows user to select more than one value

See above for more examples.

<dt>menu
<dd>List menu options when _type_ directive = 'menu'.  See above for examples.  Default is value is 0.

<dt>filter
<dd>An SQL WHERE CLAUSE entry that used {value} as a place order for user input.

<dt>no_sum_multi_trigger
<dd>Positive integer \id\. Turns off summary row values for columns with no_summary_if: \id\ if this filter has a value. It is only applicable for multi_value filters. See Example above, and in [[columns.yaml]]

<dt>no_sum_multi_week_trigger
<dd>Positive integer \id\. Turns off summary row values for columns with no_summary_if: \id\ if this filter has more than one value. It is only applicable for multi_value filters. See Example above, and in [[columns.yaml]]

<dt>aliases
<dd>see [[columns.yaml]]

</dl>

## See, Also

* [[Documentation]]
