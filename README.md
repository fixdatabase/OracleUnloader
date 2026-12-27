# OracleUnloader

**English** · [简体中文](README.zh-CN.md) · [Product page](https://www.fixdatabase.com/product/8) · [Get the software](mailto:fixdatabase@163.com?subject=OracleUnloader)

**Oracle Database data recovery**

OracleUnloader extracts table records and object definitions from readable Oracle data blocks or export files. It can also examine CLOB text and BLOB attachments when the source database will not open.

**Versions listed by FixDatabase**　Oracle Database 7, 8i, 9i, 10g, 11g, 12c, 18c, 19c, 21c, 23

## Choose a recovery path

Preserve the originals and work on copies. Identify the tables and time range you need before extracting rows.

| Situation | What to check |
| --- | --- |
| DBF data files | Prioritize the affected owner and table. Identify readable blocks and check LOB storage separately. |
| EXP or Data Pump exports | Identify the export utility. Collect every part of a Data Pump set and check the source export scope. |
| Deleted files | Scan a disk image for DBF or DMP fragments and check whether the pieces can be reassembled. |

## Inside the tool

![Illustration of DEMO.ORDERS with the object tree, table definition and a page of sample orders.](public-OracleUnloader-01-Desktop-v3-Yuhan.png)

Illustration of DEMO.ORDERS with the object tree, table definition and a page of sample orders.

## Verify the result

For a document table, compare primary keys and dates against an existing report. Check CLOB text for missing characters, open BLOB attachments in the application, then compile and test related procedures and triggers in a separate database. Record each result separately.

[Browse recovery cases](https://www.fixdatabase.com/news/type/22)

## Does a matching row count prove attachments are intact?

A row may survive while the blocks holding its attachment are missing. Open a sample from each affected date range and compare it with the original where available.

## Software access and support

This repository contains product documentation. For software access or a recovery assessment, email [fixdatabase@163.com](mailto:fixdatabase@163.com?subject=OracleUnloader) with the database version, incident time, owner, table names, export method and available dump parts. Include only redacted error messages. Keep database files, credentials and customer data out of public issues.

---

Adapted from the OracleUnloader product introduction by [FixDatabase](https://github.com/fixdatabase). · [Recovery guides](https://github.com/fixdatabase/database-recovery-guide) · [Case studies](https://github.com/fixdatabase/database-recovery-cases)
