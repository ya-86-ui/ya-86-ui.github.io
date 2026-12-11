# 过滤关键词绕过

- **场景**：`script`、`alert`、`onerror`、`img`、`javascript` 等关键字被黑名单过滤。
- **常见绕过**：
  - 大小写混合：`<ScRiPt>`、`OnErRoR`；
  - 双写嵌套：`<scr<script>ipt>`；
  - 关键字拆分 / 注释：`on/*x*/error`；
  - 编码替代：`\u0061lert`、HTML 实体、URL 编码；
  - 换等价标签 / 事件：`svg onload`、`body onload`、`details ontoggle`；
  - 无关键字执行：`eval(atob(...))`、伪协议 `javascript:`。
- **步骤**：
  1. 逐个测试被过滤的关键字；
  2. 判断是大小写敏感、删除替换还是双写防护；
  3. 选用对应变形手法构造可用 payload；
  4. 弹窗验证后再用于打目标。

**XSS 通用排查清单**：输入点 → 回显位置 → 是否存储 → 标签 / 引号 / 事件过滤 → 选绕过 payload → 触发 alert(1)。
- **Flag**：`________`

---
