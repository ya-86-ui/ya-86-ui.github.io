# CSRF（get）—— GET 型跨站请求伪造

- **原理**：服务端只靠 Cookie（`PHPSESSID`）判断“你是谁”，既没有 CSRF Token，也不校验 `Referer`；而同站请求浏览器会自动带上 Cookie，所以攻击者只要让受害者访问一条构造好的 URL，就能以受害者身份完成修改。
- **条件**：修改操作可用 GET 完成（参数全在 URL 里）+ 鉴权只依赖 Cookie + 无一次性随机参数 + 无来源校验。
- **适用场景**：改资料、改密码、加关注、下单这类“登录态下的一次性动作”；GET 型因为能塞进 `<a>`、`<img>`，危害比 POST 型更大。

## 题目信息

- **分类**：Pikachu → CSRF → CSRF（get）
- **页面**：修改个人信息表单，提交后到 `csrf_get_edit.php`
- **账号示例**：`vince / 123456`（靶场默认测试账号）
- **目标**：在不获取受害者 Cookie 的前提下，诱导其完成一次资料修改。

## 页面功能

表单提交的是 GET 请求，改动全部写在 URL 参数里：

```text
GET /pikachu-master/vul/csrf/csrfget/csrf_get_edit.php?sex=kjnk&phonenum=jn&add=n&email=j&submit=submit
Host: 127.0.0.1
Cookie: PHPSESSID=xxxx
Referer: http://127.0.0.1/pikachu-master/vul/csrf/csrfget/csrf_get.php
```

关键点：**请求里只有 Cookie，没有任何防伪造参数**。参照物是 POST + Token 的写法，那里会多一个 `token=...` 且一次一换。

## 前置知识点

**1. CSRF 成立的三个条件**

| 要素 | 本题情况 |
| --- | --- |
| 有“值得伪造”的操作 | 改个人资料 |
| 身份只由 Cookie 承载 | 只有 `PHPSESSID` |
| 请求参数可预测、无随机校验 | URL 里的 `sex/phonenum/add/email` 全是明文 |

三者缺一，CSRF 就不成立。

**2. 同源策略管的是“读”，不管“发”**

浏览器允跨站发起请求并自动附带目标站 Cookie（这正是 CSRF 的物理基础）。同源策略只阻止攻击页面**读取**响应内容，所以攻击者不需要看到结果，只要请求生效就够了。

**3. `Referer` 出现 ≠ 服务端校验了 `Referer`**

请求头里的 `Referer` 是浏览器**自动附带**的，服务端完全不看它也照样处理。判断有没有校验，唯一办法是**删掉这个头再发一次**。

## 测试流程

1. 登录靶场，进入修改个人信息页 `csrf_get.php`。
2. 填好信息提交，用 Burp Suite 抓包 —— 拿到一条 GET 请求，落到 `csrf_get_edit.php`，参数为 `sex`、`phonenum`、`add`、`email`、`submit`，**没有 token**。
3. 把整条 URL 提取出来：

```text
http://127.0.0.1/pikachu-master/vul/csrf/csrfget/csrf_get_edit.php?sex=kjnk&phonenum=jn&add=n&email=j&submit=submit
```

4. 保持浏览器登录态（Cookie 不动），新开标签页直接访问这条 URL。
5. 回到个人信息页刷新，资料已被修改 —— 说明**只要有人带着有效 Cookie 访问这条链接，服务端就照办**。

**验证来源校验**：

6. 在 Burp 里把 `Referer` 头删掉，重新发包，依然成功修改。结论：后端没有校验来源，`Referer` 只是浏览器的礼貌行为。

## 利用方式

把这条链接塞进攻击页面，等已登录的受害者上钩：

```html
<!-- 最直接：诱导点击 -->
<a href="http://靶场/.../csrf_get_edit.php?sex=hack&phonenum=110&add=x&email=x&submit=submit">点我领福利</a>

<!-- 更隐蔽：图片标签，页面加载即发起，用户完全无感 -->
<img src="http://靶场/.../csrf_get_edit.php?sex=hack&phonenum=110&add=x&email=x&submit=submit" width="1" height="1">
```

用户点开页面（或点一下链接）的瞬间，浏览器自动带上靶场 Cookie，修改请求就发出去并生效 —— 全程受害者不知情，攻击者也始终没有拿到 Cookie。

## 踩坑记录

1. **轻信 `Referer`**：抓包里看到 `Referer` 就以为有防护，其实服务端根本没读它；一定要删头复测。
2. **以为要偷 Cookie**：CSRF 的核心是“借用”受害者的登录态，不是窃取凭证，不需要 XSS 配合。
3. **把 GET 当无害**：`GET` 语义上应是“只读”，用它做修改本身就不合规，也让攻击成本降到“放个图片即可”。
4. **登录态没保持**：复测时换浏览器、清了 Cookie，请求会变成 302 跳登录页，容易误判“修不了”。
5. **改完不刷新页面**：数据库已改，但当前页面缓存还是旧值，刷新个人信息页才算验证。

## 原理总结

修改接口用 GET、参数全在 URL 里、身份只靠 Cookie、没有 Token、没有来源校验 —— 四点凑一起，攻击者只要构造一条链接并让受害者“带着登录态访问一次”，修改动作就以受害者身份完成。服务端无法区分“本人点的”和“别人诱导点的”，这就是 CSRF 的本质：**伪造的不是请求内容，而是“谁在发起请求”这件事**。

## 修复方案

1. **加 CSRF Token**：表单里带一个与会话绑定、不可预测的一次性（或每会话轮换）token，服务端比对后再执行；这是最核心的一条。
2. **状态变更改用 POST**：修改类操作一律 POST，`GET` 只用来读，顺手还能避开图片标签这种无感触发路径。
3. **校验来源**：服务端检查 `Origin` / `Referer` 是否属于本站白名单；`Origin` 在多数现代浏览器里跨站请求必带，比 `Referer` 可靠。
4. **Cookie 加 `SameSite`**：`Lax`（默认够用）或 `Strict`，从浏览器层面拦住跨站请求携带会话 Cookie。
5. **高风险操作二次确认**：改密码、换绑手机等要求重新输密码，把“一次性动作”变成“需要本人参与的动作”。

- **Flag**：`________`
