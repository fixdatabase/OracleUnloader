# OracleUnloader

[English](README.md) · **简体中文** · [产品官网](https://www.fixdatabase.com/product/8) · [获取软件](mailto:fixdatabase@163.com?subject=OracleUnloader)

**Oracle Database 数据恢复**

Oracle 数据库无法打开或导出文件受损时，OracleUnloader 可从可读数据块和导出文件中提取表记录及对象定义，并检查 CLOB 长文本与 BLOB 附件。

**产品资料列出的适用版本**　Oracle Database 7、8i、9i、10g、11g、12c、18c、19c、21c、23

## 按现有材料选择恢复路径

保留原件，在副本上操作。先列出需要恢复的表和时间范围，再检查可用材料。

| 现场情况 | 检查步骤 |
| --- | --- |
| DBF 数据文件 | 先按用户和表名确定优先级，识别可读数据块，单独检查大对象存储。 |
| EXP 或 EXPDP 导出文件 | 确认导出工具，收集数据泵导出集的全部分卷，并核对导出范围。 |
| 文件误删 | 在磁盘镜像中查找 DBF 或 DMP 碎片，评估重组条件。 |

## SYSTEM 表空间不可用时，先看什么？

数据库无法进入 `MOUNT` 或 `OPEN` 状态时，记录完整报错及参数，包括 `ORA-00600` 的具体参数。先确定关键表所属的表空间。即使 `system01.dbf` 缺失，其他表空间的可读文件中仍可能保留目标表记录。

导入中断时，先确认导出工具是 `EXP` 还是 `EXPDP`。数据泵导出集要收齐各分卷，检查缺失部分。恢复结果可按批次交付脚本，也可将表记录和可恢复的对象直接导入兼容的 Oracle 目标库。核验长文本前先比对源库和目标库字符集。

## 软件界面

![SALES.ORDERS 界面示意。左侧为对象树，右侧展示建表语句和分页订单样例。](OracleUnloader.png)

SALES.ORDERS 界面示意。左侧为对象树，右侧展示建表语句和分页订单样例。

## 如何核验结果

核验文档表时，先按主键和日期与历史报表比对。逐项核对 CLOB 中文及特殊字符，用业务程序打开 BLOB 附件，再到独立测试库检查存储过程和触发器的编译状态与执行结果。各项分别记录。

[浏览恢复案例](https://www.fixdatabase.com/news/type/22)

## 行数一致就能确认附件完整吗？

主记录可读时，大对象所在的数据块仍可能缺失。应分时段抽查附件，若有原件则逐项比对。

## 软件获取与技术支持

本仓库提供产品文档。获取软件或咨询恢复方案，请发邮件至 [fixdatabase@163.com](mailto:fixdatabase@163.com?subject=OracleUnloader)，说明数据库版本、故障时间、用户、表名、导出方式和现存分卷清单。报错信息请先脱敏，勿在公开讨论中上传数据库文件、账号凭据或客户数据。

---

[微信公众号原文](https://mp.weixin.qq.com/s?__biz=MzY5NjU1NjM3Ng==&mid=2247483744&idx=1&sn=5e73527a7d72ee5f497ef44041855255&chksm=f46a4f57c31dc641a80e98ba9b20ed3c5d473681461c8d0219d55f45bcef3c4cd7abd108a7e5#rd) · 2026-12-27 · [技术指南](https://github.com/fixdatabase/database-recovery-guide/blob/main/README.zh-CN.md) · [客户案例](https://github.com/fixdatabase/database-recovery-cases/blob/main/README.zh-CN.md)
