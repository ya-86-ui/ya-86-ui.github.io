# 2. Redis 流量

- **报文特征**：Redis 基于 TCP，默认端口 `6379`；通信为 RESP 协议（简单字符串 / 数组 / bulk string），命令形如 `SET`、`GET`、`KEYS`、`CONFIG`、`FLUSHALL`，明文可直接读出键值。
- **常见可提取内容**：
  - 读写的键名与键值（常含 flag）；
  - 数据库选择、过期时间、配置项；
  - 写入 SSH 公钥、计划任务、WebShell 等利用痕迹；
  - 认证口令（若有 `AUTH` 命令）。
- **分析步骤**：
  1. Wireshark 按 `tcp.port == 6379` 过滤 Redis 流量；
  2. 跟随流解析 RESP 命令序列，逐条还原 `SET/GET/CONFIG` 操作；
  3. 提取键值对，重点看疑似 flag、密钥、公钥字段；
  4. 结合写入内容判断利用方式，从键值 / 配置中取 flag。
- **常用工具 / 过滤**：Wireshark、`redis-cli` 对照、RESP 结构人工解析；过滤 `redis`、`tcp.port==6379`。
- **Flag**：`________`
