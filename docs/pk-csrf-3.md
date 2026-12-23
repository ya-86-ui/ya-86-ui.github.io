# CSRF（Token）—— Token 校验与一次性判定

- **原理**：表单里多了一个隐藏的 CSRF Token，服务端提交时校验。如果这个 token **提交后不失效、只与会话绑定**，那它就是一个可重放的固定值；攻击者把抓到的 token 一起预置进自己的伪造表单，受害者浏览器带着自己的 Cookie 和这个 token 提交，校验照样通过。
- **条件**：token 可跨请求复用（session 绑定型）+ 鉴权仍只靠 Cookie + 未校验请求来源；若 token 是严格一次性且每次随机，则需宏 + Grep-Extract 才能自动化。
- **适用场景**：带隐藏 token 的改资料、改密码类表单；考点不在“有没有 token”，而在“token 的生命周期够不够短”。

## 题目信息

- **分类**：Pikachu → CSRF → CSRF（Token）
- **页面**：会员中心修改资料（姓名 / 性别 / 手机 / 住址 / 邮箱），表单里带隐藏 `token`
- **工具**：Burp Suite **Community**（免费版，Proxy / Repeater / Generate CSRF PoC 全部具备）
- **浏览器**：Edge
- **目标**：判断 token 是否一次性；若可复用，用 PoC 完成一次真实的 CSRF 利用。

## 页面功能

表单里多了一个肉眼看不见的字段：

```html
<form action="..." method="POST">
  <input type="hidden" name="token" value="随机串">
  <input name="sex" ...>
  <input name="phonenum" ...>
  <input name="add" ...>
  <input name="email" ...>
  <input type="submit" name="submit" value="submit">
</form>
```

抓到的请求体形如 `sex=..&phonenum=..&add=..&email=..&token=..&submit=submit`，Cookie 里是 `PHPSESSID`。

## 前置知识点

用「通行证」打个比方，把这一串概念串起来：

| 概念 | 通行证比喻 | 实际含义 |
| --- | --- | --- |
| CSRF Token | 门票 | 服务端发进表单的随机值，提交时校验，用来确认请求来自本站页面 |
| 一次性 token | 单次票 | 提交一次即作废，下次必须换新的 |
| session 绑定 token | 年卡 | 只跟登录会话绑定，提交后不失效，可反复使用 |
| 重放 Replay | 拿旧票再刷一次 | 把抓到的请求改参数再发一遍 |
| 宏 + Grep-Extract | 自动取票机 | 宏负责自动访问页面，Grep-Extract 从响应里抠出新 token 填进请求 |
| PoC | 样票 | 填好参数、打开即自动提交的表单网页，用来诱导受害者触发 |

**关键认知**：CSRF 的本质不是“偷走受害者的 Cookie 或 token”，而是**让受害者自己的浏览器带着 Cookie 和 token 把请求发出去**。服务端看到有效登录态和有效 token，就认定是本人操作。

## 测试流程

**步骤 1：先判断 token 是不是一次性（关键分岔点）**

1. 浏览器正常登录，提交一次改资料表单，Burp 的 Proxy → HTTP history 抓到这条 POST。
2. 右键 → Send to Repeater。
3. 在 Repeater 里改一个参数（例如姓名改成 `test`），点 Send。
4. 判断标准**不是**“请求发出去没有”，而是看 Response 有没有报错，并回浏览器刷新会员中心，确认资料是否真的被改。

实测结论：资料确实被改 → token 可复用，属于「年卡」型 → 走简单路，**不需要搭宏 + Grep-Extract**。

如果这一步发现 token 是一次性的（改完报错、资料没变），才需要上宏 + Grep-Extract 去自动领新票。

**步骤 2：分清「验证」和「利用」**

- Repeater 改参数 Send：攻击者自己在操作，只用于**验证漏洞存在**。
- 真正的 CSRF：要让受害者在登录状态下，用**他自己的浏览器**触发提交。攻击者没法去操作受害者的 Burp。

## 利用思路

从已验证可重放的那条 POST 请求出发，生成一个自动提交的表单页面：

1. 回到 HTTP history，选中那条改资料的 POST 请求。
2. 右键 → Engagement tools → **Generate CSRF PoC**。
3. 弹窗里已经自动生成 HTML：表单、参数、token 全部预置好；把参数改成你要写的目标值。
4. 点 **Copy HTML**，粘到记事本，另存为 `poc.html`。

PoC 的结构就是「隐藏字段表单 + 一句自动提交」：

```html
<form action="http://靶场/.../csrf_token_edit.php" method="POST" id="poc">
  <input type="hidden" name="sex" value="hacker">
  <input type="hidden" name="phonenum" value="123456">
  <input type="hidden" name="add" value="attack">
  <input type="hidden" name="email" value="a@a.com">
  <input type="hidden" name="token" value="抓到的token值">
</form>
<script>document.getElementById("poc").submit();</script>
```

## 操作步骤

1. 用 Edge 先登录 Pikachu，把会员中心开着，保持登录态。
2. 打开 `poc.html`：可以直接双击（Edge 关联 .html）；如果 `file://` 跨站提交被拦，就把文件丢进 phpstudy / Apache 的网站目录，用 `http://127.0.0.1/poc.html` 访问。
3. 页面加载即自动提交，页面可能一闪而过或直接跳走，属正常现象。
4. 回会员中心刷新，资料已被改成 PoC 里的值。
5. 在 Burp 的 HTTP history 里能看这条提交请求，以及它携带的 Cookie 与 token。

## 踩坑记录

1. **“发出去 ≠ 改成功”**：Repeater 里请求在网络层一定能发出，要看 Response 有没有报错，再刷新页面确认数据真的变了。
2. **想用循环抓包凑 token**：每次刷新页面 token 会变，盲目循环抓到的 token 和最终要发的那条对不上；正确顺序是先判断 token 是否一次性。
3. **Copy HTML 没反应**：Burp 的 Copy HTML 是**静默复制**，没有任何提示。先去记事本 `Ctrl+V` 验证；为空就在代码区 `Ctrl+A`、`Ctrl+C` 手动复制。
4. **右键菜单里没有 Generate CSRF PoC**：确认用的是 Burp Suite Community（官方免费版就有这个功能），并且选中的确实是改资料的 **POST** 请求。
5. **双击 poc.html 没效果**：多半是没保持登录态，或者 `file://` 下的跨站提交被浏览器拦了；改放本地网页服务器、用 `http://127.0.0.1/...` 访问。
6. **天狐工具箱左侧显示「全部工具 (0)」**：V5.0 是**框架更新包**，官方发布说明里明确本次不附带工具包，需要覆盖在 3.0+ 版本上，或自行添加工具（选 exe / bat / cmd / lnk → 填名称与分类 → 保存）。做本题直接用 Burp Community 即可。
7. **想找破解版 Burp**：不采用。官方免费 Community 版已覆盖 Proxy、Repeater、Generate CSRF PoC，足够完成整个流程；第三方修改版有侵权与木马风险。

## 排错清单

| 现象 | 排查方向 |
| --- | --- |
| 请求发出去了但资料没变 | 看 Response 报错；刷新会员中心确认；检查 token 是否一次性 |
| Copy HTML 无反应 | 静默复制，先 Ctrl+V 验证；不行就手动 Ctrl+A / Ctrl+C |
| 右键菜单没有 Generate CSRF PoC | 确认是 Community 版，且选中的是改资料的 POST 请求 |
| 双击 poc.html 没效果 | 未保持登录态；或 file:// 跨站提交被拦，改放本地网页服务器访问 |
| 天狐显示全部工具 (0) | V5.0 是框架包不带工具，正常现象 |

## 原理总结

这道题真正的考点是 **token 生命周期**。token 存在不等于防护有效：只要它提交后不失效、可跨请求复用，攻击者就能把抓到的 token 一起预置进伪造表单，受害者的浏览器照样带着自己的 Cookie 和这个固定 token 提交成功。

解题思路应该由简到繁：先抓一条正常提交请求扔进 Repeater、改参数再发一次 —— 一次就能判出“走简单路（直接 PoC）”还是“走复杂路（宏 + Grep-Extract）”。能复用就不要去搭宏。

## 修复方案

1. **token 必须一次性且不可预测**：用密码学安全随机源生成，与会话绑定，**每次校验后立即作废、下次重新下发**；这是让重放和预置型 PoC 同时失效的关键。
2. **校验来源**：服务端检查 `Origin` / `Referer` 是否属于本站白名单，跨站表单提交直接拒绝。
3. **Cookie 加 `SameSite`**：`Lax` 能拦住大部分跨站 POST，`Strict` 更彻底。
4. **token 不放进表单而是走自定义请求头**：前端用 JS 读 token 后放进 `X-CSRF-Token`，跨站表单无法设置自定义头，配合 CORS 预检基本堵死这类 PoC。
5. **高风险操作二次确认**：改密码、换绑手机要求重新输入原密码，把“一个请求即可生效”变成“必须本人参与”。

- **Flag**：`________`
