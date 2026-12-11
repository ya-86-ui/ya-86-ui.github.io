# 1. 请求方式

- **原理**：HTTP 通过请求方法（Method）标识对资源执行的操作，常见 `GET`、`POST`、`HEAD`、`PUT`、`DELETE`、`OPTIONS`、`PATCH`。题目常要求改用指定方法提交参数，或通过修改方法绕过前端 / 服务端校验。
- **常见方法与用途**：
  - `GET`：参数拼在 URL query 中，用于查询，数据暴露在地址栏；
  - `POST`：参数放在请求体（body），用于提交 / 写入，相对隐藏；
  - `HEAD`：只返回响应头，不返回主体，常用于探测资源是否存在；
  - `PUT`：上传 / 覆盖指定资源；`DELETE`：删除资源；
  - `OPTIONS`：探测服务器允许的方法与跨域配置；
  - `PATCH`：局部更新资源。
- **题目常见考点**：
  - 页面只接受 POST，需要把 GET 参数改成 POST body 提交；
  - 后端按方法判断权限，改方法后访问受限功能；
  - 前端按钮限制提交方式，抓包直接改 Method 重放；
  - 通过 `OPTIONS` / `HEAD` 探测隐藏接口与目录。
- **抓包 / 改包步骤**：
  1. 抓包查看请求行、方法、参数位置（query / body）与响应头；
  2. 按题目要求把方法改成 GET / POST / 其他方法；
  3. 相应地把参数移到 URL 或请求体，注意 `Content-Type`（`application/x-www-form-urlencoded`、`multipart/form-data`、`application/json`）；
  4. 重放请求，对比响应内容变化，从中读取 flag。
- **常用工具**：Burp Suite Repeater / Intruder、浏览器开发者工具 Network、`curl`、HackBar。
- **Flag**：`________`

---
