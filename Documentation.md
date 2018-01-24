VReports provides a simple means of reporting on any Relational Database.

Reports configured using the following four YAML configuration files

* main.yaml
* table_joins.yaml
* columns.yaml, and
* controls.yaml

## YAML Config files

The four config files need to be in the same subdirectory.   If you have multiple reports, say Customers, and Orders, you would place them in subdirectories as follows

```
myapp
|-- vreports
    |-- customers
        |-- columns.yaml
        |-- controls.yaml
        |-- main.yaml
        |-- table_joins.yaml
    |-- orders
        |-- columns.yaml
        |-- controls.yaml
        |-- main.yaml
        |-- table_joins.yaml
    |-- products
        |-- columns.yaml
        |-- controls.yaml
        |-- main.yaml
        |-- table_joins.yaml
```

### Environment variables

VReports uses [vlib](http://github.com/dlink/vlib) Config Module, which allows the inclusion of bash-like environment variables, that are prefixed with a dollar sign ($)

Examples

```
   - name   : shopify_id
     select : p.sid
     type   : integer
     link   : $BASEURL/%s
     default: true
```

To escape a dollar sign ($) use two: ($$)

### main.yaml

Example main.yaml file for a database of books.
```
report_title    : Books Report
base_table      : books
base_table_alias: b
debug_cgi       : false
debug_sql       : false
display_num_rows: 100
sort_by         : book_id:asc

database:
   engine: mysql
   host  : 108.100.11.18
   db    : books
   user  : books
   passwd: $BOOKS_DB_PASS
```

