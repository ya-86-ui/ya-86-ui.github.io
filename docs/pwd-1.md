# 弱口令

- **原理**：用户使用简单易猜的口令（如 `123456`、`admin123`、`password`、`qwerty`），可被字典枚举快速命中。
- **爆破前判断**：
  - 用户名常见 `admin`、`root`、`test`、`guest`、`user`；
  - 有无验证码、锁定机制、请求频率限制；
  - 登录请求是表单 POST、JSON 还是 Basic 认证。
- **常用工具**：Burp Suite Intruder、Hydra、`medusa`、`fcrackzip`（压缩包）、在线弱口令字典。
- **步骤**：
  1. 找到登录入口（后台、FTP、SSH、数据库、题目登录框）；
  2. 抓包分析请求结构与账号参数名；
  3. 用弱口令字典对常见用户名爆破，注意绕过验证码 / 锁定；
  4. 登录成功后在后台页面、配置或数据库中找 flag。
- **常见弱口令示例**：`admin/admin`、`admin/123456`、`root/root`、`test/test`、`guest/guest`、`password/123456`。
- **Flag**：`________`
