# MySQL 结构

- **原理**：通过 `information_schema` 系统库查询当前数据库的库名、表名、列名结构，是联合 / 报错 / 盲注取数据的基础。
- **常用查询**：
  - 所有库：`select schema_name from information_schema.schemata`
  - 某库所有表：`select table_name from information_schema.tables where table_schema='库名'`
  - 某表所有列：`select column_name from information_schema.columns where table_name='表名'`
- **步骤**：
  1. 先查当前库名 `database()`；
  2. 按库名列出所有表，找疑似 flag / 用户表；
  3. 按表名列出所有列，定位存放 flag 的字段；
  4. `select flag from 表名` 取内容；高版本可看 `mysql.innodb_table_stats` 等绕过 information_schema 限制。
- **Flag**：`________`
