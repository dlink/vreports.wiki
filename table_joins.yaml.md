## Overview

The table_joins.yaml configuration file defines all the SQL table joins.

**Simple example**

```
   c:
      clause: join customers c on o.customer_id = c.id
```
The table alias 'c' is defined to have an SQL join statement used in the FROM clause.   In this case the 'o' alias is the main table defined in main.yaml.

The resultant SQL will be this:
```
from
   orders o
   join customers c on o.customer_id = c.id
```

**Advanced Example:**

```
   oi:
      clause: left join order_items oi on o.id = oi.order_id
      to_many: true

   v:
      require: oi
      clause: left join variants v on oi.variant_id = v.id

   p:
      require: v
      clause: left join products p on v.product_id = p.id
```
In this example the aliases 'oi', 'v', and 'p' are associated with table joins.  The 'required' keyword is used to require additional joins.  In this example the 'p' alias's join statement requires the 'v' alias's join statement which in turn requires the 'oi' alias's join statement.   

The resultant sql will look like this
```
from
   orders o
   left join order_items oi on o.id = oi.order_id
   left join variants v on oi.variant_id = v.id
   left join products p on v.product_id = p.i
```

Note 1/24/2018 - added new directive:

<dl>
<dt>to_many
<dd>true | false.  Declares table has adding many rows for each row in the base table.   This in determining the necessary join tables in the Count SQL - for determining the Row Count, and Report Paging
</dl>

## See, Also

* [[Documentation]]