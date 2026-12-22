# CSRF（post）—— POST 型跨站请求伪造

- **原理**：修改接口改成 POST 后，攻击者没法只靠“一条链接”让受害者完成操作，但可以在自己的页面里放一张表单，用 JS 自动 `submit()`；跨站 POST 照样会自动带上目标站 Cookie，服务端只认 Cookie 就照办。
- **条件**：POST 接口 + 鉴权只靠 Cookie + 无 CSRF Token + 无来源校验；比 GET 型多一个门槛 —— 必须能把受害者带到攻击者可控的页面上。
- **适用场景**：改资料、改密码、转账、下单等“提交后即生效”的操作；POST 版比 GET 版更难被随手触发，但仍然完全可被利用。

## 题目信息

- **分类**：Pikachu → CSRF → CSRF（post）
- **页面**：修改个人信息表单 `csrf_post.php`，提交到 `csrf_post_edit.php`
- **请求形态**：POST，表单体为 `sex`、`phonenum`、`add`、`email`、`submit`
- **目标**：验证“只带 Cookie 的 POST 请求”能被跨站伪造，且不依赖 XSS。

## 页面功能

正常提交一次，抓到的请求体如下：

```text
POST /pikachu-master/vul/csrf/csrfpost/csrf_post_edit.php HTTP/1.1
Host: 127.0.0.1
Cookie: PHPSESSID=xxx
Content-Type: application/x-www-form-urlencoded

sex=test&phonenum=13800000000&add=testaddr&email=test@test.com&submit=submit
```

请求里有 `PHPSESSID`，**没有任何 token**。参数名和值都是可预测的，这就是可利用点。

## 前置知识点

**1. GET 型和 POST 型的差别只在“怎么把请求发出去”**

| | GET 型 | POST 型 |
| --- | --- | --- |
| 触发方式 | 一条 URL，`<a>`、`<img>` 都能触发 | 必须有一张表单 + 自动提交 |
| 攻击页面要求 | 不需要，链接贴哪儿都行 | 需要一个受害者能访问的页面（http 托管） |
| 防御侧重 | 改 POST、加 Token | 加 Token、校验来源 |

差别是门槛，不是“能不能”。POST 型一旦受害者落到攻击页面，效果与 GET 型一样。

**2. 自动提交表单的三件套**

`action`（打到哪个接口）、`method`（必须 post）、隐藏字段（把参数填死），最后一句 JS 调 `.submit()`。表单不需要用户点按钮，页面一加载就提交。

**3. 同源策略不阻止“跨站提交表单”**

浏览器允许跨站 POST，也允许带上目标站的 Cookie（受 `SameSite` 影响）。它只阻止攻击页面**读取响应**。所以攻击者看不见结果也不影响成功。

## 测试流程

**用 Repeater 验证（最稳）**

1. 浏览器挂 Burp 代理，登录 Pikachu，进入 CSRF(post) 页。
2. 随便填内容提交，抓到 `csrf_post_edit.php` 的 POST 请求，右键 Send to Repeater。
3. 在 Repeater 里改请求体，例如：

```text
sex=hacker&phonenum=123456&add=attack&email=a@a.com&submit=submit
```

4. 保留请求头 `Cookie: PHPSESSID=xxx`（必须是当前有效会话），点 Send。
5. 回浏览器刷新个人信息页，资料已变 —— 漏洞存在。

这一步的关键：**Repeater 发包不需要浏览器指向 Burp 代理**，只要 Cookie 有效就能独立发送；代理只在抓包阶段需要。

**用恶意页面验证（模拟真实攻击）**

1. 写一个带隐藏字段的表单页面，`action` 指向靶场的 `csrf_post_edit.php`，`method="post"`，末尾用 JS 自动提交。
2. 把这个 html 放到能通过 `http://` 访问的位置（例如本机起一个静态服务）。
3. 保持靶场登录态，访问该页面，再刷新个人信息页看结果。

## 利用方式

```html
<form action="http://靶场/vul/csrf/csrfpost/csrf_post_edit.php" method="post" id="csrftest">
    <input name="sex" value="hacker">
    <input name="phonenum" value="123456">
    <input name="add" value="attack">
    <input name="email" value="a@a.com">
    <input name="submit" value="submit">
</form>
<script>document.getElementById("csrftest").submit();</script>
```

受害者打开这个页面的一瞬间，表单自动提交，浏览器附带靶场 `PHPSESSID`，资料被改。整个过程用户只看到页面“闪了一下”。

**注意**：这个 html 不能双击本地打开（`file://` 会被浏览器安全策略拦），要放到 web 服务里用 `http://` 访问，才更接近真实场景。

## 踩坑记录

1. **直接双击本地 html**：`file://` 协议下跨站提交被浏览器拦掉，控制台报 `NS_BINDING_CANCELLED`，请求根本没发出去。根因是本地文件协议限制，不是代码写错。
2. **以为是“持久日志没勾”**：火狐开发者工具的持久日志只影响抓包留存，和请求被取消是两件事，别往那边查。
3. **Repeater 还要挂代理**：Repeater 是 Burp 自己发包，不经浏览器，只要 Cookie 有效就能测；代理只在“浏览器 → Burp 抓包”这一段必要。
4. **用看源码判断是否生效**：改资料类操作看页面展示值就够了，源码里看不到数据库状态。
5. **Cookie 过期**：Repeater 里拿着旧会话发包，服务端会当未登录处理，返回登录页或报错，容易误判“没漏洞”。

## 原理总结

POST 型 CSRF 的要点有三条：请求只靠 Cookie 鉴权；参数可预测、无 token；跨站表单提交浏览器不拦。攻击者需要的只是一个能让受害者访问的页面 —— 一旦落地，自动提交的表单就替代了 GET 型里的那条链接。**POST 只提高了触发门槛，没有改变“服务端无法区分本人操作和被诱导操作”这一根因。**

## 修复方案

1. **加 CSRF Token**：表单里嵌入与会话绑定、不可预测的 token，服务端在执行前比对；这是 POST 型最关键的一条。
2. **校验来源**：检查 `Origin` / `Referer` 是否属于本站白名单，`Origin` 在跨站 POST 中通常必带，比 `Referer` 可靠。
3. **Cookie 加 `SameSite`**：`Lax` 已能拦住大部分跨站 POST，`Strict` 更彻底。
4. **重要操作二次确认**：改密码、换绑手机要求重新输入原密码，把“自动提交即可生效”变成“必须本人参与”。
5. **自定义请求头**：要求前端带一个非简单请求头（如 `X-Requested-With`），配合 CORS 预检，让跨站表单无法直接通过。

- **Flag**：`________`
