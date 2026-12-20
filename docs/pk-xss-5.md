# DOM 型 XSS（输入框 + click me!）

- **原理**：前端 JS 从输入框读出 `value`，用 `innerHTML` 拼成 `<a href='...'>` 塞进页面，全程不转义，浏览器把输入当 HTML 解析。payload 不经过服务器。
- **条件**：Source 是输入框取值 `document.getElementById("text").value`，Sink 是 `innerHTML` 字符串拼接，中间无过滤。
- **适用场景**：搜索框、昵称/评论预览等「本地拼接显示」功能；与反射型（服务端回显）、存储型（payload 入库）并列。

## 题目信息

- **分类**：Pikachu → Cross-Site Scripting → DOM 型 XSS
- **页面**：XSS 分组里带输入框和 `click me!` 按钮的那一题；从 URL `?text=` 取参数的 DOM 型 XSS-X 见 [pk-xss-4](pk-xss-4.md)
- **目标**：输入框填入 payload，点按钮生成链接，再点该链接触发弹窗。

## 源码逐行解析

页面核心 JS：

```javascript
function domxss(){
    var str = document.getElementById("text").value;
    document.getElementById("dom").innerHTML = "<a href='"+str+"'>what do you see?</a>";
}
```

配套 HTML：一个 `id="text"` 的输入框、一个按钮，点击按钮执行 `domxss()`。

逐行拆开：

1. `document.getElementById("text").value` 取输入框里的内容存进 `str`——这就是 Source，完全可控。
2. `innerHTML` 是危险 Sink：它把拼好的字符串当 HTML 解析，而不是当纯文本显示。
3. 拼接模板拆开：固定前缀 `<a href='` + 可控部分 `str` + 固定后缀 `'>what do you see?</a>`：

```html
<a href='【我们输入的内容】'>what do you see?</a>
```

4. 全程没有任何过滤或转义：`'`、`>`、`<`、`onclick` 都原样进入 HTML。

注意：直接填 `<script>alert(1)</script>` 一般不会成功——它落在 `href` 属性值内部，只会被当成一段地址字符串，不是独立的脚本块。要生效必须先「逃出属性」。

## 三种利用思路

### 思路一：闭合单引号，给 a 标签加点击事件

Payload（输入框直接填）：

```
' onclick="alert('xss')">
```

拼接后的真实 HTML：

```html
<a href='' onclick="alert('xss')">'>what do you see?</a>
```

分步理解：

1. 开头的 `'` 把写死的 `href='` 闭合，`href` 值变成空；
2. `onclick="alert('xss')"` 成为 `<a>` 新增属性，点击链接文字即执行弹窗；
3. 后面的 `>` 把标签头收尾；
4. 剩下 `'>what do you see?</a>` 交给浏览器容错解析，不影响执行。

操作流程：填入 payload → 点 `click me!` → 页面出现 `what do you see?` → 点击它，弹窗出现。

### 思路二：闭合 a 标签，新建 img 悬浮触发

```
'><img src="#" onmouseover="alert('xss')">
```

```html
<a href=''><img src="#" onmouseover="alert('xss')">'>what do you see?</a>
```

1. `'` 闭合 `href`；
2. `>` 关掉 `<a href=''>` 这个标签头；
3. `<img ...>` 新建图片标签，`onmouseover` 表示鼠标移上去就弹窗；
4. `src="#"` 是无效地址，图片加载失败不影响事件。

比思路一少一步点击：生成后鼠标悬停即触发。

### 思路三：javascript 伪协议

```
javascript:alert(1)
```

```html
<a href='javascript:alert(1)'>what do you see?</a>
```

`href` 原生支持 `javascript:` 伪协议，点击链接直接执行里面的 JS，不需要闭合引号。参数里不能再出现单引号（会和外层 `href='` 撞车），要用字符串时改写成 `alert(1)`、`alert(document.domain)` 这类不带引号的形式即可。

## 验证标准

弹出写着 `xss`（或 `1`）的提示框，说明输入被当代码执行，DOM 型 XSS 利用成功。

## 踩坑记录

1. **别和 `?text=` 那题混了**：本题从输入框 `value` 取数据，payload 填在输入框、点按钮生成；`?text=` 那题从 URL 取参数，payload 写在地址栏。原理相同，入口不同。
2. **看清引号**：模板是 `href='`，就用 `'` 闭合；若是 `href="`，必须改用 `"`。中文全角引号浏览器不认。
3. **DOM 型抓包看不到 payload**：payload 由浏览器 JS 本地拼接，后端返回的原始源码里没有它，抓包只能看到「干净」的初始页面。
4. **`innerHTML` 本身不等于漏洞**：关键看拼进去的内容是否可控且未转义；写死的内容用 `innerHTML` 也没问题。
5. **`<script>` 塞进属性里不执行**：`href` 里的标签只会被当成文本或地址，必须先闭合引号或标签逃出属性。

## 修复思路

- 用 `textContent` 替代 `innerHTML`，只当文本渲染；
- 必须拼 HTML 时，对数据做实体转义（`&`、`<`、`>`、`"`、`'`）；
- 用 `createElement` + 属性赋值（`a.href = str`）代替字符串拼接，并校验 `javascript:` 等危险协议。

- **Flag**：`________`
