# 1. Data（ICMP 数据段）

- **原理**：ICMP 报文由类型、代码、校验位、标识、序列号与 **Data（数据段）** 组成。题目常把 flag 或编码数据藏在 ICMP 回显请求 / 应答（Type 8 / 0）的载荷字段中，需要逐包提取数据段并还原。
- **报文结构要点**：
  - 类型 Type、代码 Code 标识报文用途（8 回显请求、0 回显应答）；
  - 标识符 ID、序列号 Sequence 用于匹配请求应答；
  - **Data 数据段**：载荷内容，可能是明文、Hex、Base64、二进制或自定义编码；
  - 关联的 Length（长度）与 LengthBinary（二进制长度）用于校验数据段字节数。
- **常见藏数据手法**：
  - 每个 ICMP 包数据段存一个字符 / 一段编码；
  - 数据段为 Hex 串、Base64、图片 / 文件二进制；
  - 用 ID、序列号或长度差异编码信息（ Length / LengthBinary 对比）。
- **分析步骤**：
  1. Wireshark 按 `icmp` 过滤 ICMP 报文；
  2. 逐包查看 Data 数据段内容，按序号 / 应答关系排序；
  3. 拼接数据段，判断是明文、Hex、Base64 还是二进制；
  4. 解码 / 还原后核对 flag 格式；若信息藏在长度 / 序列号差异中，对比 Length 与 LengthBinary 提取编码。
- **常用工具**：Wireshark、`tcpdump`、Hex 解码 / Base64 解码、binwalk（提取夹带文件）。
- **Flag**：`________`
