#  Market HBase Project

A small **Apache HBase** project that stores products, suppliers and sales in a single table called **`market`**.

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Table Design](#-table-design)
- [Project Files](#-project-files)
- [Requirements](#-requirements)
- [How to Run](#-how-to-run)
- [Example Queries](#-example-queries)
- [Documentation](#-documentation)

---

## 📌 Overview

| | |
|---|---|
| **Table** | `market` |
| **Row key** | Product ID (`P001` to `P010`) |
| **Column families** | `product_info`, `supplier_info`, `sales_info` |
| **Records** | 10 products, 9 cells each |

---

## 🗂️ Table Design

Each column family groups data that is read together, so a query can load only what it needs.

### 🔵 `product_info`: what the product is
| Qualifier | Example |
|---|---|
| `name` | Laptop |
| `category` | Electronics |
| `price` | 1200.00 |

### 🟢 `supplier_info`: who supplies it
| Qualifier | Example |
|---|---|
| `supplier_name` | Tech Supply Co |
| `supplier_country` | USA |
| `contact` | +1-555-0101 |

### 🟠 `sales_info`: how it sells
| Qualifier | Example |
|---|---|
| `quantity_sold` | 150 |
| `revenue` | 180000.00 |
| `last_sale_date` | 2024-01-15 |

> All values are stored as strings.

---

## 📁 Project Files

| File | Description |
|---|---|
| [`market_script.txt`](market_script.txt) | HBase shell script: creates the table, inserts the data, runs the queries |
| [`NTI_Market_HBase_Documentation.docx`](Market_HBase_Documentation.docx) | Full documentation: setup, expected output for every command, sample data |
| [`design.png`](design.png) | Diagram of the table design |

---

## ⚙️ Requirements

- Linux virtual machine (VirtualBox or VMware)
- Java JDK 8 or 11
- Apache HBase installed

Check your setup:

```bash
java -version
hbase version
```

---

## ▶️ How to Run

**1. Start HBase**

```bash
start-hbase.sh
jps          # HMaster should be listed
```

**2. Run the script**

```bash
hbase shell market_script.txt
```

**3. Run it again (optional)**

The `create` command fails if the table already exists, so drop it first:

```bash
hbase shell
disable 'market'
drop 'market'
exit
```

---

## 🔍 Example Queries

| Query | Command |
|---|---|
| Get one product | `get 'market', 'P001'` |
| Scan only supplier data | `scan 'market', {COLUMNS => 'supplier_info'}` |
| Filter electronics | `scan 'market', {FILTER => "SingleColumnValueFilter('product_info','category',=,'binary:Electronics',true,true)"}` |
| Count products | `count 'market'` |

---

## 📖 Documentation

The Word document has the full step-by-step guide, including the expected output of every command.

👉 [Open the documentation](Market_HBase_Documentation.docx)

