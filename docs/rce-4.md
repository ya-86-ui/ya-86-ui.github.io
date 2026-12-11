# 读取源代码

- **原理**：通过文件包含 / 伪协议读出 PHP 源码，用于审计隐藏逻辑、密钥、校验绕过点；常与 `php://filter` 搭配。
- **常用手法**：
  - `php://filter/read=convert.base64-encode/resource=index.php`：Base64 编码输出源码；
  - `php://filter/convert.iconv.*` 编码过滤；
  - 直接包含日志 / 配置文件查看源码。
- **步骤**：
  1. 用 `php://filter` Base64 编码读出目标 PHP 源码；
  2. 解码后通读，找硬编码密钥、注释 flag、后门函数；
  3. 依据源码逻辑构造进一步利用的 payload；
  4. 拿到最终 flag。
- **Flag**：`________`

**RCE 通用排查清单**：找执行函数 / 包含参数 → 确认可执行与伪协议开关 → 构造代码 / 读文件 payload → 列目录定位 flag → 读取并提交。
- **Flag**：`________`

---
