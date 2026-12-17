# DOM 型 XSS

- **原理**：页面 JS 从输入框（或 URL）读出数据，用 `innerHTML` 拼进页面，未做转义，浏览器把输入当成 HTML 解析执行。payload 不经过服务器，全程在浏览器端完成，服务端毫不知情。
- **条件**：存在 Source（数据入口，如输入框、`location.hash`）和危险 Sink（如 `innerHTML`、`eval`），两者之间无防护。
- **适用场景**：前端 JS 动态拼接链接、提示文本、卡片内容；与反射型（URL 参数经服务器反射）、存储型（payload 入库）并列，是第三类 XSS。

## 题目信息

- **分类**：Pikachu → Cross-Site Scripting → DOM 型 XSS
- **题目位置**：`vul/xss/xss_dom.php`（本地 Pikachu 环境）
- **目标**：在输入框注入事件属性，点链接触发 `alert(1)`，证明存在 DOM 型 XSS。

## 漏洞原理：浏览器自己拼出来的漏洞

DOM 型 XSS 的数据流：

```
输入框 → JS 读取（Source）→ innerHTML 拼进 <a href='...'>（Sink）→ 浏览器解析执行
```

关键概念：

- **DOM**：浏览器把 HTML 源码解析成一棵可被 JS 操作的对象树；HTML 是死说明书，DOM 是搭好的活模型。
- **Source / Sink**：Source 是数据入口（输入框、`location.hash`），Sink 是危险出口（`innerHTML`、`eval`）；两者之间无防护即为 DOM 型漏洞。
- **反射 / 存储 / DOM 的区别**：反射型 payload 在 URL 参数、经服务器反射；存储型 payload 存进数据库；DOM 型全程发生在浏览器，服务端收不到 payload。

## 解题步骤

### 1. 扔探针，看落点

输入普通文字 `123456`（别用特殊符号），点「click me」。F12 → Elements（元素）→ Ctrl+F 搜 `123456`，看到落点：

```html
<a href='123456'>what do you see?</a>
```

结论：输入被塞进 `<a>` 标签的 `href` 属性里，且被单引号包着——不是两个标签中间。这决定了 payload 写法：先闭合引号、再加事件属性，而不是直接插 `<script>`。

> 坑：一开始搜 `click` 找到的是页面自带的按钮 `<input onclick="domxss()">`，那是触发漏洞函数的按钮，跟输入无关。要搜自己输入的内容。

### 2. 构造 payload

目标是让输入逃出 `href`，变成能执行代码的事件属性：

```html
' onclick='alert(1)
```

拼进去后真实 HTML 变成：

```html
<a href='' onclick='alert(1)'>what do you see?</a>
```

拆解：开头 `'` 闭合 `href` → 空格 → `onclick='alert(1)'` 成为真事件 → 末尾页面自带的 `'` 把 `onclick` 的值补全。

### 3. 触发

填入 payload → 点「click me」生成链接 → 再点生成的「what do you see?」链接 → 弹出 `1`。

## 踩坑记录

1. **缺开头的闭合引号**：写成 `onclick='alert(1)'` 少了最前面的 `'`，`onclick` 留在 `href` 里被当地址，点链接跳到 404。开头必须有 `'` 关掉 `href`。判断技巧：点链接跳 404、地址栏出现 `xss/ onclick`，就是没闭合的典型信号。
2. **中文全角引号**：输入法打出的 `' '` 浏览器不认，必须英文半角 `'`。
3. **onclick 要点才触发**：光生成链接不会弹窗，必须点那个链接。用 `onerror` 型则加载即触发，但本题闭合属性后用 `onclick` 最直接。
4. **DOM 型不用 Burp**：payload 不发给服务器，抓包抓不到，直接在输入框输即可。

## 验证标准

弹窗出现 = `alert(1)` 被执行 = 漏洞成立。CTF 用弹窗证明能执行代码，实战中同样位置可换成窃取 Cookie、打后台等。

## 修复思路

- 用 `textContent` 代替 `innerHTML`（只当文本，不解析标签）；
- 对进入 `innerHTML` 的数据做 HTML 实体转义；
- 用安全的 DOM API（如 `createElement` + `textContent`）替代字符串拼接。

- **Flag**：`________`
