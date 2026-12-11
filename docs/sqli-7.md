# Cookie 注入

- **原理**：登录状态存在 Cookie 中，后端直接把 Cookie 值拼进 SQL，注入点在 Cookie 而非 URL / 表单。
- **利用**：Burp 抓包后在 Cookie 字段加注入语句，配合报错 / 盲注取数据。
- **典型**：`Cookie: id=1 and updatexml(1,concat(0x7e,database()),1)`。
- **步骤**：
  1. 抓包查看请求头中的 Cookie 字段；
  2. 在 Cookie 值后拼接单引号、`and 1=1/1=2` 判断注入；
  3. 选用报错 / 联合 / 盲注方式，逐层爆出库名、表名、列名；
  4. 读取 flag 所在记录并提交。
- **Flag**：`________`
