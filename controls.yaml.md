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

## See, Also

* [[Documentation]]
