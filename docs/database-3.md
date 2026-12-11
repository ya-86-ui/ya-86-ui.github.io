# 3. MongoDB 流量

- **报文特征**：MongoDB 基于 TCP，默认端口 `27017`；通信使用 BSON 文档结构，命令以 `find`、`insert`、`update`、`aggregate`、`$query` 等形式出现，文档内字段与值成对出现。
- **常见可提取内容**：
  - 查询 / 插入的集合名、字段名与文档值；
  - 用户账号口令、密钥；
  - 文档中直接存储的 flag；
  - 聚合 / 投影操作泄露的敏感字段。
- **分析步骤**：
  1. Wireshark 按 `tcp.port == 27017` 过滤 MongoDB 流量；
  2. 跟随流解析 BSON 文档，还原查询条件与返回记录；
  3. 提取集合名、字段与文档值，定位疑似 flag / 账号字段；
  4. 对照查询语句与返回结果，读出最终 flag。
- **常用工具 / 过滤**：Wireshark、BSON 解析工具、`mongosh` 对照；过滤 `mongodb`、`tcp.port==27017`。
- **Flag**：`________`
