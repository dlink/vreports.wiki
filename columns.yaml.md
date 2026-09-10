## Overview

The columns.yaml configuration file determines what columns are displayed by default, can be displayed, how they are displayed, and if they can be used in summaries (GROUP BY).

**Simple Example:**

```
- name   : first_name
  select : c.first_name
```

The table alias 'c' is defined in [[table_joins.yaml]].  The column header name will be 'First Name'

**Advanced Examples:**

```
- name    : has_giftwrapping
  select  : if(o.gw_price > 0, 'Yes', 'No')
  aliases : o
  group_by: true
    
- name    : order_date
  select  : date(convert_tz(o.created, 'UTC', 'US/Eastern'))
  aliases : o
  type    : date
  group_by: true
  default : true
    
- name    : bill_address
  select  : >
     replace(concat_ws(', ', ba.address1, ba.city, br.code, ba.postcode,
             bc.name), '  ', ' ')
  aliases : ba,br,bc
```

In these examples the _aliases_ directive is needed, because it is not the first term in the _select_ directive, and can not be determined by VReports.  Other wise VReports will Error out with this message:

    Unable to determine table alias from sql_code: '... specify an 'alias' value. Alias not Alphanumeric"

The _type_ directive determines how the data will be displayed. see _types_ below

The _group_by_ directive means you can summarize by this column, and it will appear in the "Summarize By" Dropdown menu in 'Customize Report'.  Default = No.

The _default_ directive means the columns should be displayed when first run. 

## Directives Defined
<dl>

<dt>name
<dd>Identifier for the code (REQUIRED)

<dt>display
<dd>Identifier for Humans. Defaults to _name_ with '_' changed to spaces and first letters capitolized.  eq.: first_name --> First Name

<dt>select
<dd>Any SQL select clause to retrieve one value. (REQUIRED) It must use SQL table name aliases which are either the base table alias defined in [[main.yaml]], or defined in [[table_joins.yaml]]<p>

```
Eq.: b.title
     date(convert_tz(o.created, 'UTC', 'US/Eastern'))
     case when b.publish_date < subdate(now() - interval 40 year) then 'In Public Domain' else ''
```

<dt>aliases
<dd>Comma separated list of table aliases for all the columns involved in the _select_ directive.  (REQUIRED) - unles the _select_ directive is in the simplest form of &lt;alias&gt;.&lt;column_name&gt;

```
Eq. - name  : product
      select: pr.name
      # <-- No aliases required

Eq. - name   : order_date
      select : date(o.order_date)
      aliases: o      # <-- Aliases required
      group_by: true
      type   : date
      default: true

Eq. - name   : name
      select : concat_ws(' ', p5.value, p6.value)
      aliases: p5,p6    # <-- Aliases required
```

<dt>group_by
<dd>true | false.  The _group_by_ directive means you can summarize by this column, and it will appear in the "Summarize By" Dropdown menu in 'Customize Report'.  Default is false.

<dt>mode
<dd>aggregate  - Used to disable column from non-aggregate mode.  See Special case below, for 'Count', the only use case.  Default is null.

<dt>aggregate_func
<dd>count | sum | avg. SQL aggregate function
 Used to define aggregatable fact columns in 'group_by' mode
 The aggregate_func is applied to the 'select' directives value.
 Defaults to Blank -- Which is disabled it.

```
Eq. - name   : units
     select : s.units
     type   : integer
     aggregate_func: sum
     default: true
```

<dt>aggregate_func2
<dd>An alternative to aggregate_func. You do not simply apply an aggregate function, like sum(), to the select clause but specify exactly what the aggregate select clause should be. This gives you more control over complex queries.

```
Eq. - name   : weeks_supply
     select : round(s.oh_units / s.units, 1)
     aliases: s
     type   : number
     aggregate_func2: round(sum(s.oh_units) / sum(s.units), 1)
     default: true
```

<dt>no_summary_totals
<dd>When summary totals are turned on - to not show totals for this column.

```
Eq. - name   : mtd
     select : s.mtd
     type   : integer
     aggregate_func: sum
     no_summary_totals: true
```

<dt>no_summary_if
<dd>Positive integer \id\.  Turns off summary value in summary totals row if \id\ corresponds to a mult_value_trigger: \id\ in [[Controls.yaml]] and that filter has more than one value

```
Eq. - name   : oh_units
      display: OH Units
      select : s.oh_units
      type   : integer
      aggregate_func: sum
      no_summary_if: 1
      default: true
```

<dt>link
<dd>Turn value in to a hyperlink.  Uses python's %s variable substitution.

```
Eq. - name   : b_book_name
     display: Bookserver Book Name
     select : e.book_key
     group_by: true
     link   : http://bookreports.mysite.com/bookdetails.py?book=%s
```

If additional_conf_file is passed into the ReportBase constructor then its parameters can be used in links as well
```
   - name   : handle
     select : p.handle
     type   : string
     link   : https://{shopify.site_url}/products/%s
     default: true
```

<dt>link_select
<dd>A SQL expression that returns the complete hyperlink for the current row.
The value is selected internally and is not displayed as a separate report
column. Use _aliases_ for every table referenced by the expression.

```
Eq. - name       : product_id
     select     : p.id
     aliases    : p,s
     link_select: concat(s.admin_url, '/manage/products/edit/', p.id)
```

Unlike _link_, which formats a configured URL using the displayed value,
_link_select_ can generate a different URL for each row.


<dt>report_link, and report_key
<dd>Allows linking into other reports:

```
Eq. - name   : has_adopted
     select : >
	case when pa.professor_id is null then 'No'
	     else 'Yes' end
     aliases: pa
     report_link: adoptions.py
     report_key : professor_id
     group_by: true
```
Will produce the following link:

```
<a href='adoptions.py?professor_id?40013'>Yes</a>
```
It also automatically selecting the report_key column into the report.

<dt>type
<dd><p>Determine how field is displayed. Options are:</p>

<table>
  <tr>
    <th>type</th>
    <th>example</th>
    <th>Default Sort Order</th>
  </tr><tr>
    <td>string (default)</td>
    <td>Complete</td>
    <td>asc</td>
  </tr><tr>
    <td>date</td>
    <td>01/29/25</td>
    <td>desc</td>
  </tr>
  </tr><tr>
    <td>time</td>
    <td>05:29 pm</td>
    <td>desc</td>
  </tr>
  </tr><tr>
    <td>datetime</td>
    <td>01/29/2025 5:29pm</td>
    <td>desc</td>
  </tr>
  </tr><tr>
    <td>id</td>
    <td align="right">388276</td>
    <td>desc</td>
  </tr><tr>
    <td>integer</td>
    <td align="right">388,276</td>
    <td>desc</td>
  </tr><tr>
    <td>number</td>
    <td align="right">388,276</td>
    <td>desc</td>
  </tr><tr>
    <td>money</td>
    <td align="right">53,541.00</td>
    <td>desc</td>
  </tr><tr>
    <td>dollars</td>
    <td align="right">$53,541.00</td>
    <td>desc</td>
  </tr><tr>
    <td>round_dollar</td>
    <td align="right">$53,541</td>
    <td>desc</td>
  </tr><tr>
    <td>percent</td>
    <td align="right">6.98%</td>
    <td>desc</td>
  </tr>
</table>
<dt>class
<dd>Add an HTML class attribute to the column

<dt>minor
<dd>true | false.  Indicate a minor data point, possibly for developer use only.  Minor fields are displayed to the user in a lighter color in the Column chooser.  Defaults to false

<dt>default
<dd>true | false.  Whether column is displayed initially. Defaults to false

</dl>

## Special Cases


You should have a 'count' column with default='true' to be used
in 'group_by' mode.  With 'mode: aggregate',
It will be disabled when not in 'group_by' mode

```
- name   : count
  select : '*'
  aliases: o
  mode   : aggregate
  aggregate_func: count
  type   : integer
  default: true
```

It is best to list columns that have 'aggregate_func' at the end so the columns with 'group_by' will appear on the left.

## See, Also

* [[Documentation]]

