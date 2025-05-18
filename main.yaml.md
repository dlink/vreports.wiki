Example main.yaml file for a database of books.
```
# Book Report - main.yaml

report_title    : Books Report
base_table      : books
base_table_alias: b
debug_cgi       : false
debug_sql       : false
display_num_rows: 100
show_totals     : false
sort_by         : book_id:asc

# The following is option.  
#   If used it overrides database values in environment variable VCONF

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

<dt>show_totals
<dd>Display the "totals row" on reports with summarize_bys by default

<dt>sort_id
<dd>Default sort order.  Ex.: book_id:asc becomes "ORDER BY book_id asc" in the SQL generated

<dt>database
<dd>(optional) Database connection parameters.  The parameters are passed directly to _vlib_ Db module. Db engines supported: MySQL, and MSSQL.  (case insensitive).  It is recommended to use an environment variable for the database password, so that you can check your yaml files into source control.</br>

If no database parameters are given VReports uses the database parameters defined by the config file pointed to by VCONF.   See [vlib](html://github.com/dlink/vlib) for more information about the VCONF environment variable.

See: http://github.com/dlink/vlib

</dl>

## See, Also
* [[Documentation]]
