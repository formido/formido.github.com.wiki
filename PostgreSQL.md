##### Sample of nice formatting

```sql
WITH items AS (
    SELECT
        *
        ,date_part('year',created_at)    AS year
        ,date_part('month',created_at)   AS month
        ,date_part('quarter',created_at) AS quarter
    FROM invoice_items
  )
  SELECT DISTINCT
      sku
      ,year
      ,month
      ,quarter
      ,sum(price) OVER (PARTITION BY year)          AS yearly_total
      ,sum(price) OVER (PARTITION BY year, month)   AS monthly_total
      ,sum(price) OVER (PARTITION BY year, quarter) AS quarterly_total
      ,sum(price) OVER (PARTITION BY month)         AS month_number_total
      ,sum(price) OVER (PARTITION BY quarter)       AS quarter_number_total
  FROM items
  ORDER BY 1,2,3,4
```

[I also like the sample here.](http://stackoverflow.com/a/3160565/274561)

##### Rules for formatting SQL

* `;` on own line
* Bracket statement with select and `;`
* only use parentheses to disambiguate
* select, from, group by, order by, where get own lines
* don't uppercase keywords
* indent join, indent on, indent and
* put ands on left side, ors on right side
* put 'on' target on same line
* put join target on same line
* each select, groupby, order by target gets own line
* each select, groupby, order by target has comma prepended
* case gets own line unless it's too long
* put a space on each side of equals (=)
* indent right side ORs and ASes so they line up
* prefer 2 spaces for indents
* list joined table name in join expression first
* whens and thens on own lines, line them up, else on own line

TODO:

- [ ] Add an example

