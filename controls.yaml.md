The controls.yaml configuration file creates filter options for VReport users in 'Customize Report'. 

Each control parameter that is given a value creates an SQL WHERE CLAUSE entry

**Simple Example**

```
- name   : email
  filter : o.email like '%{value}%'
```

**Advance Examples**


## See, Also

* [[Documentation]]
