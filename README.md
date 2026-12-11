# NTI Market HBase Project

A small HBase project that stores product, supplier and sales data in one table called `market`.

## What is in this project

The table `market` has a row for each product (row keys P001 to P010), and the data is grouped into three column families:

| Column family | Qualifiers | What it stores |
|---|---|---|
| `product_info` | name, category, price | What the product is |
| `supplier_info` | supplier_name, supplier_country, contact | Who supplies it |
| `sales_info` | quantity_sold, revenue, last_sale_date | How it sells |

## Files

- `market_script.txt` - HBase shell script: creates the table, inserts 10 products (90 cells), then runs example queries (get, scan, filter, update, count, delete).
- `NTI_Market_HBase_Documentation.docx` - full documentation with setup steps, expected output for each command, and the sample data.
- `design.png` - diagram of the table design.

## How to run

Requires a Linux virtual machine with HBase installed.

```
start-hbase.sh
hbase shell market_script.txt
```

Run the script again only after dropping the table: `disable 'market'` then `drop 'market'`.
