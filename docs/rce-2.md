# 文件包含

- **原理**：程序通过参数动态包含文件（`include` / `require` / `include_once`），参数可控即可包含本地文件或远程文件，配合日志、Session、图片马、伪协议执行代码。
- **分类**：
  - 本地文件包含（LFI）：包含服务器已有文件；
  - 远程文件包含（RFI）：`allow_url_include=On` 时可包含远程 URL。
- **常见参数**：`?file=`、`?page=`、`?path=`、`?template=`、`?include=`。
- **步骤**：
  1. 测试包含参数能否读 `/etc/passwd`、`../../../../etc/passwd`；
  2. 有过滤时用路径穿越、`php://filter`、编码绕过；
  3. 配合日志文件（Nginx/Apache 日志）、Session 文件、上传图片马注入代码；
  4. 包含成功后执行命令或读取 flag。
- **Flag**：`________`
