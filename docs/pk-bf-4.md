# token 防爆破

- **原理**：服务端每次访问登录页下发一个随机 token（藏在表单隐藏字段里），提交时校验，用来阻止自动化脚本。但服务端只校验 token「是不是它发的、是不是最后一次发的」，没有限制领取次数、没有和登录尝试次数 / IP / 时间绑定、也没有失败次数限制或账号锁定。token 只是给爆破加了一道「每次请求前先领新 token」的工序，而这道工序完全可以自动化。
- **条件**：表单提交带 `token` 隐藏字段；服务端认「最后一次下发的 token」，领完立刻用、中间不插入其他访问，token 就一直有效；token 可被自动化搬运。
- **适用场景**：带 CSRF / 一次性 token 的登录表单，token 未做一次性销毁、未与会话绑定；可用 Burp 的 CSRF Token Tracker 插件自动搬运 token 后继续爆破。

## 题目信息

- **分类**：Pikachu → 暴力破解 → token 防爆破?
- **题目位置**：`vul/burtforce/bf_token.php`（本地 Pikachu 环境）
- **目标**：自动搬运页面下发的 token，爆破出正确的用户名和密码。

## 漏洞原理：token 挡不住会搬运它的脚本

服务端设计 token 的目的是防自动化：不会先访问页面拿 token、直接反复提交的傻脚本会被拦在 token 校验上。但缺陷在于：

1. 没有限制获取 token 的次数——可以无限次刷新登录页领新的；
2. 没有把 token 和登录尝试次数 / IP / 时间绑定；
3. 没有失败次数限制或账号锁定。

关键时序：服务端只认「最后一次发的 token」。领完立刻用，中间不插入其他访问，它就一直是「当前有效」的——不需要猜，只需要搬运。本质上 token 防的是「不会先访问页面再提交」的脚本，防不住会自动搬运 token 的工具。

## 解题步骤

### 1. 抓包分析

- 浏览器访问登录页，看 Response，找到 `<input type="hidden" name="token" value="...">`。
- 抓登录 POST，确认参数：`username`、`password`、`token`、`submit`。

### 2. 配置 CSRF Token Tracker 插件

- Extender → BApp Store → 搜 **CSRF Token Tracker** → Install。
- 打开插件标签页，填两项：
  - **Host**：照抄 HTTP history 里请求的 `Host:` 头（如 `127.0.0.1`，有无端口要一致）；
  - **Name**：填 `token`（抓取包里看到的参数名）。
- 勾选 Enabled。

### 3. 让插件生效

刷新一次登录页，让响应流过 Burp——看到 Value 列自动出现一串值，说明插件已经抓到 token。这一步不能跳过，否则 Intruder 里 token 不会被替换。

### 4. Intruder 爆破

- 登录 POST 请求右键 → Send to Intruder。
- Positions：清掉默认标记，只在密码的值两边加 `§`，token 那格不动。
- Payloads：加载密码字典，Payload type 选 Simple list。
- Options：线程数调小（如 5），别把靶场打挂。
- Start attack。

### 5. 判定成功

不要只看 Length。判断标准：响应里**没有** `username or password is not exists` 这句话的，才是真正登录成功；长度明显跳出一大截的那条就是。Pikachu 默认账号密码是 `admin / 123456`。

## 踩坑记录

| 坑 | 现象 | 解决 |
| --- | --- | --- |
| Host 填错 | Value 列一直空 | 照抄 HTTP history 里的 `Host:` 头，含不含端口要完全一致 |
| 没让登录页响应流过 Burp | 插件抓不到 token | 先 GET 一次登录页，看到 Value 出现值再爆破 |
| 插件干扰浏览器手动登录 | Repeater 成功但浏览器失败 | 取消插件的 Enabled 勾选，浏览器整个重开，Ctrl+F5 强刷登录页再手输 |
| 误判「欢迎」 | 以为 `taylor` 是密码 | 页面导航栏固定带「欢迎」字样，搜到它不算成功，要看有没有错误提示 |
| 只差 1–2 字节的长度差异 | 以为是密码 | 那是噪声，长度差一大截才可疑 |

## 修复思路

- token 使用一次后立即销毁（一次性）；
- token 与会话、具体操作绑定，不接受任意重放；
- 增加失败次数限制、验证码或 IP 限流，让爆破本身不可行。

## 避坑总结

1. **先让插件抓到 token**：必须先 GET 一次登录页、Value 列出现值，再送 Intruder，否则 token 不被替换。
2. **Host 必须照抄**：含端口 / 不含端口、大小写都要和 history 里的请求头完全一致，否则 Tracker 匹配不到。
3. **判定看错误提示，不只看长度**：以响应里有没有 `username or password is not exists` 为准；导航栏固定字样、1–2 字节的长度差都是噪声。
4. **线程数调小**：避免并发把本地靶场打挂；token 只认最后一次下发，并发过高可能互相挤掉 token。

- **Flag**：`________`
