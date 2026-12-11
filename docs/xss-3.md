# DOM 反射

- **原理**：漏洞发生在前端 JS 中，脚本读取 URL / 输入并通过 `innerHTML`、`document.write`、`eval`、`location` 等 DOM 接口写入页面，恶意代码不经过后端。
- **常见危险 sink**：`innerHTML`、`outerHTML`、`document.write`、`eval`、`setTimeout`、`location.href`、`window.name`、`document.referrer`。
- **步骤**：
  1. 查看页面 JS 源码，找用户可控数据进入 DOM 接口的位置；
  2. 构造 payload 控制该参数触发脚本；
  3. 注意 CSP 与前端转义，必要时用事件 / 伪协议绕过；
  4. 触发弹窗或读取敏感信息。
- **Flag**：`________`
