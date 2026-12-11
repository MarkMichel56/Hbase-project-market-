# NTI Market HBase Project

HBase table `market` with three column families (`product_info`, `supplier_info`, `sales_info`), row key Product ID (P001 to P010).

## Files
- `market_script.txt` - HBase shell script (create table, 90 puts, queries)
- `NTI_Market_HBase_Documentation.docx` - project documentation with design, steps and expected output
- `design.png` - table design diagram

## Run
```
start-hbase.sh
hbase shell market_script.txt
```
