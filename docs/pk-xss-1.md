# 反射型 XSS（get）

- **原理**：恶意 payload 通过 GET 请求的 URL 参数传给后端，服务端未转义即原样回显到页面，浏览器解析后一次性执行脚本。payload 不存入数据库，刷新或关闭后即消失，属于反射型（非持久化）XSS。
- **条件**：输入点的值会被拼进页面 HTML；标签、引号或事件属性未被过滤 / 转义；参数走 URL 查询字符串（get）。
- **适用场景**：搜索框、回显提示、带参数的展示页；用来验证服务端是否对用户输入做了输出编码。

## 题目信息

- **分类**：Pikachu → Cross-Site Scripting → 反射型 xss(get)
- **题目位置**：`vul/xss/xss_reflected_get.php`（本地 Pikachu 环境）
- **目标**：在输入点注入脚本，触发 `alert(1)`（弹窗），证明存在反射型 XSS。

## 漏洞原理

GET 型反射 XSS 的输入随 URL 一起发出，服务端把参数值直接拼进返回的 HTML。由于没有对 `<`、`>`、引号等做 HTML 实体编码，攻击者构造的脚本标签会被浏览器当成页面代码解析执行。

特点：

1. **一次性**：脚本只在当前这次请求 / 链接里执行，不落地存储；
2. **需要诱导**：真实场景要把带 payload 的链接发给受害者点击，脚本在受害者浏览器里跑；
3. **get 暴露在地址栏**：payload 完整可见于 URL，容易被 WAF 或过滤规则识别。

## 解题步骤

### 1. 探测回显位置

在输入框先填一个明显的探测串（如 `test123`），提交后看页面回显在哪个位置——是落在普通文本、标签之间，还是某个属性值里。回显位置决定 payload 要不要闭合引号 / 标签。

### 2. 测试基础脚本

填入：

```html
<script>alert(1)</script>
```

提交后若弹窗，说明 `<script>` 标签未被过滤、可直接执行。地址栏会看到参数被 URL 编码后带上这段脚本。

### 3. 被过滤时换事件 payload

如果 `<script>` 被过滤或不弹窗，改用标签 + 事件属性：

```html
<img src=x onerror=alert(1)>
<svg onload=alert(1)>
<body onload=alert(1)>
```

### 4. 常用绕过手法

- 标签被过滤：换 `img` / `svg` / `body` / `details` 等标签；
- 大小写绕过：`<ScRiPt>alert(1)</ScRiPt>`；
- 双写绕过：`<scr<script>ipt>alert(1)</scr</script>ipt>`；
- 事件属性：`onclick`、`onmouseover`、`onerror`、`onload`；
- 编码：HTML 实体、URL 编码、`javascript:` 伪协议。

### 5. 判定成功

页面弹出 `alert(1)` 对话框即成功。进一步利用时可把 `alert(1)` 换成窃取 Cookie 的脚本（如 `alert(document.cookie)`），配合请求外发。

## 避坑总结

1. **先定位回显位置**：落在文本里还是属性引号内，决定是否需要先闭合引号 / 标签。
2. **get 型 payload 会进 URL**：注意空格、引号、尖括号在地址栏的编码表现，必要时用 Burp 抓包改包看原始回显。
3. **反射型不持久**：刷新页面 payload 就没了，别误以为没存上；它和存储型的区别在于是否落地。
4. **优先用事件标签兜底**：`<script>` 被拦时，`img onerror`、`svg onload` 通常更容易绕过。

- **Flag**：`________`
