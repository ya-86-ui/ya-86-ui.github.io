# 302 跳转

- **原理**：`index.php` 返回 302 临时重定向，`Location` 指回首页，同时把 flag 写在 302 响应正文（body）里；浏览器收到 302 会自动跟随跳转，直接丢弃带 flag 的正文，只显示跳转后的首页，于是 flag 被浏览器“吃掉”。
- **条件**：不跟随跳转、直接查看 302 原始响应的响应体，即可拿到 flag。
- **适用场景**：页面点击后原地跳回、看不到任何敏感信息，但敏感内容其实藏在重定向响应的 body 里。

## 题目信息

- **分类**：Web → SSRF → 302 跳转
- **副标题**：HTTP 临时重定向
- **页面**：首页只有一句 “No Flag here!” 和一个 “Give me Flag” 链接，指向 `index.php`。
- **目标**：拦住 302 跳转、读取 302 响应正文里的 flag。

## 现象：点了没反应

1. 打开首页，显示 “No Flag here!”，附带 “Give me Flag” 链接。
2. 点链接跳到 `index.php`，结果又被弹回首页，什么 flag 都没有。

迷惑点：flag 明明就在响应里，但用浏览器看永远看不到——浏览器自动跟随了 302，把带 flag 的响应正文丢了。

## 核心原理：flag 藏在 302 响应体里

用工具看 `index.php` 的原始响应（不跟随跳转）：

```http
HTTP/1.1 302 Moved Temporarily
Location: /index.html
...

ctfhub{xxxxxxxx}
```

关键点：

- `index.php` 返回 302 临时重定向，`Location: /index.html` 让浏览器跳回首页；
- 服务器在 302 响应正文（body）里附带了 flag；
- 浏览器看到 302 会自动跟随跳转到 `/index.html`，把带 flag 的正文直接丢弃，只显示跳转后的 “No Flag here!” 页面。

一句话：flag 在 302 响应的正文里，浏览器自动跳转把它藏了；要看 flag，就得拦住跳转、看原始响应。

## 解题步骤

### 方法 A —— curl 看原始响应（最快）

不要加 `-L`（`-L` 会跟随跳转，就看不到 flag 了）：

```bash
curl -i http://challenge-xxx:10800/index.php
```

`-i` 显示响应头 + 响应体，flag 就在最后：

```http
HTTP/1.1 302 Moved Temporarily
Location: /index.html
...
ctfhub{23298317bfe677589c6393b2}
```

> ⚠️ 千万别用 `curl -L`，那会跟着跳到 `index.html`，flag 就没了——这正是浏览器的行为。

### 方法 B —— Burp Suite 抓包（最直观）

1. 浏览器开代理指向 Burp，抓包；
2. 访问 `http://challenge-xxx:10800/index.php`；
3. 在 Burp 的 Proxy → HTTP history 里点这个请求；
4. 看 Response 标签页：顶部响应头有 302 Found、`Location: /index.html`，下面的 Response body 里就是 flag。

关键：看 302 那条响应的 body，不要看跟随跳转后的那条。

### 方法 C —— 浏览器开发者工具

1. F12 打开开发者工具 → Network（网络）标签；
2. 勾选 Preserve log（保留日志）；
3. 访问 `index.php`；
4. 在请求列表里点 `index.php` 这一条 → 看 Response 标签；
5. 302 响应的正文里就是 flag。

## 为什么题目归在 SSRF

这道题本身只是“看 302 响应体”，但它的背景是 SSRF 里的重定向绕过知识点：

在真正的 SSRF 题中，经常用 302 跳转来绕过限制——比如服务器禁止直接访问内网地址，可以让它访问一个外部 URL，那个 URL 302 跳转到 `http://127.0.0.1/flag.php`，curl 跟随跳转后就访问到了内网。

本题是这个知识点的“极简演示版”：体会“302 跳转 + 响应体”这个组合，只是 flag 直接放在了 302 的 body 里，不需要构造 SSRF 链。

## 考点总结

1. **浏览器看不到 flag 是正常的**：它自动跟随 302 跳转，把带 flag 的正文丢了。
2. **curl 别加 `-L`**：跟随跳转就看不到 flag 了。
3. **看的是 `index.php` 那条 302 响应**，不是跳转后的 `index.html`。
4. **flag 在响应正文（body）里**，不在响应头的 `Location` 里。

- **Flag**：`________`
