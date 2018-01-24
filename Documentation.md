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

[[main.yaml]]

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

<dl>
<dt>report_title:
<dd>Display title of your report

<dt>base_table:
<dd>The first database table mentioned in the FROM clause

<dt>base_table_alias:
<dd>The alias used to reference the base table.  ie.  if you want the book title in columns.yaml you specify b.title

<dt>debug_cgi
<dd>Display all cgi parameter at the top of the report

<dt>debug_sql
<dd>Display SQL generated at the top of the report

<dt>display_num_rows
<dd>Number of rows to display in report.  Paging is used to see more rows

<dt>sort_id
<dd>Default sort order.  Ex.: book_id:asc becomes "ORDER BY book_id asc" in the SQL generated

<dt>database
<dd>Database connection parameters.  The parameters are passed directly to [vlib](http://github.com/dlink/vlib) Db module. Db engines supported: MySQL, and MSSQL.  (case insensitive).  It is recommended to use an environment variable for the database password, so that you can check your yaml files into source control.

</dl>
