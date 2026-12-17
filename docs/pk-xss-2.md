# 反射型 XSS（post）

- **原理**：恶意 payload 通过 POST 请求的表单字段传给后端，服务端未转义即回显到页面，浏览器解析后一次性执行脚本。与 get 版同属反射型（不落地存储），区别只在于输入走表单 POST 提交，payload 不出现在 URL 地址栏。
- **条件**：表单提交后的值被拼进页面 HTML；标签、引号或事件属性未被过滤 / 转义；参数随 POST body 发送。
- **适用场景**：登录框、查询表单、留言式提示页；用来对比 get / post 两种传参方式下服务端的输出编码是否一致。

## 题目信息

- **分类**：Pikachu → Cross-Site Scripting → 反射型 xss(post)
- **题目位置**：`vul/xss/xss_reflected_post.php`（本地 Pikachu 环境）
- **目标**：在表单字段注入脚本，触发 `alert(1)`（弹窗），证明存在 post 型反射 XSS。

## 漏洞原理

post 型反射 XSS 的输入随表单提交到 body，服务端把字段值直接拼进返回的 HTML，没有对 `<`、`>`、引号等做 HTML 实体编码，浏览器便把脚本标签当成页面代码执行。

与 get 版的对比：

1. **payload 不在地址栏**：值藏在 POST body 里，刷新页面不会保留，浏览器历史记录里也看不到；
2. **同样一次性**：脚本只在当前请求执行，不存入数据库；
3. **抓包更关键**：因为地址栏不显示 payload，判断过滤规则、复现请求要靠 Burp 抓包 / Repeater 重放。

## 解题步骤

### 1. 探测回显位置

在表单（Username / Password 这类输入框）先填探测串 `test123`，提交后看回显落在普通文本、标签之间还是属性引号内。

### 2. 抓包看原始请求

Burp 拦截提交请求，确认 payload 字段在 POST body 里；在 Response 里查看服务端是否原样输出了尖括号和引号。这一步能区分是前端过滤还是服务端转义。

### 3. 测试基础脚本

输入框填入：

```html
<script>alert(1)</script>
```

提交后若弹窗，说明标签未被过滤、可直接执行。

### 4. 被过滤时换事件 payload

```html
<img src=x onerror=alert(1)>
<svg onload=alert(1)>
<body onload=alert(1)>
```

### 5. 常用绕过手法

- 标签被过滤：换 `img` / `svg` / `body` / `details` 等标签；
- 大小写绕过：`<ScRiPt>alert(1)</ScRiPt>`；
- 双写绕过：`<scr<script>ipt>alert(1)</scr</script>ipt>`；
- 事件属性：`onclick`、`onmouseover`、`onerror`、`onload`；
- 编码：HTML 实体、URL 编码、`javascript:` 伪协议。

### 6. 判定成功

页面弹出 `alert(1)` 对话框即成功。需要复现请求时，在 Burp Repeater 里重放那条 POST；进一步可把 `alert(1)` 换成窃取 Cookie 的脚本。

## 避坑总结

1. **post payload 不在地址栏**：别在 URL 里找脚本，要看 POST body 和 Response 回显。
2. **刷新会丢**：post 反射型同样不持久，刷新后表单恢复空白属正常现象。
3. **区分前后端过滤**：抓包看服务端回显——若 body 里脚本已被转义，是服务端过滤；若原样发出只是浏览器没执行，再查前端限制。
4. **get / post 原理一致**：payload 思路和绕过手法与 get 版通用，差别只在传参与复现方式。

- **Flag**：`________`
