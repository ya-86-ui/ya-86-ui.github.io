# 反射型 XSS

- **原理**：恶意 payload 通过 URL 参数传给后端，未转义即回显到页面，点击链接后脚本一次性执行，不存入数据库。
- **判断方法**：在输入框 / 参数处输入探测字符串（如 `<script>alert(1)</script>`、`<img src=x onerror=alert(1)>`），查看是否原样回显并触发弹窗。
- **常见绕过**：
  - 标签被过滤：`<img onerror>`、`<svg onload>`、`<body onload>`、`<details ontoggle>`；
  - 大小写 / 双写：`<ScRiPt>`、`<scr<script>ipt>`；
  - 事件属性：`onclick`、`onmouseover`、`onerror`、`onload`；
  - 编码：HTML 实体、URL 编码、`javascript:` 伪协议。
- **步骤**：
  1. 定位回显输入点与回显位置；
  2. 测试标签、引号、事件属性是否被转义；
  3. 根据过滤规则选可触发的 payload；
  4. 触发 `alert(1)` 即完成题目，需要时配合 Cookie 窃取脚本。
- **Flag**：`________`
