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
```

<dl>

<dt>name
<dd>see [[columns.yaml]]

<dt>display
<dd>see [[columns.yaml]]

<dt>type
<dd>string | date | multiple | checkbox | menu | no_op. Determine the type of filter. Default is string.  See examples above

<dt>filter
<dd>An SQL WHERE CLAUSE entry that used {value} as a place order for user input.

<dt>aliases
<dd>see [[columns.yaml]]

</dl>

## See, Also

* [[Documentation]]
