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

## What if SYSTEM is unavailable?

If the database cannot reach `MOUNT` or `OPEN`, record the full error and parameters, including any `ORA-00600` arguments. Map the priority tables to their tablespaces. Even if `system01.dbf` is missing, readable files from other tablespaces may still contain records for those tables.

For an interrupted import, identify whether `EXP` or `EXPDP` created the dump. Collect all Data Pump parts and check for missing segments. The team can deliver scripts for a staged import or load records and recoverable objects into a compatible Oracle database. Compare the source and target character sets before checking long text.

## Inside the tool

![Illustration of SALES.ORDERS with the object tree, table definition and a page of sample orders.](OracleUnloader.png)

Illustration of SALES.ORDERS with the object tree, table definition and a page of sample orders.

## Verify the result

For a document table, compare primary keys and dates against an existing report. Check CLOB text for missing characters, open BLOB attachments in the application, then compile and test related procedures and triggers in a separate database. Record each result separately.

[Browse recovery cases](https://www.fixdatabase.com/news/type/22)

## Does a matching row count prove attachments are intact?

A row may survive while the blocks holding its attachment are missing. Open a sample from each affected date range and compare it with the original where available.

## Software access and support

This repository contains product documentation. For software access or a recovery assessment, email [fixdatabase@163.com](mailto:fixdatabase@163.com?subject=OracleUnloader) with the database version, incident time, owner, table names, export method and available dump parts. Include only redacted error messages. Keep database files, credentials and customer data out of public issues.

---

[Original WeChat article in Chinese](https://mp.weixin.qq.com/s?__biz=MzY5NjU1NjM3Ng==&mid=2247483744&idx=1&sn=5e73527a7d72ee5f497ef44041855255&chksm=f46a4f57c31dc641a80e98ba9b20ed3c5d473681461c8d0219d55f45bcef3c4cd7abd108a7e5#rd) · 2026-12-27 · [Recovery guides](https://github.com/fixdatabase/database-recovery-guide) · [Case studies](https://github.com/fixdatabase/database-recovery-cases)
