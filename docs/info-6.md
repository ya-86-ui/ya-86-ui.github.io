# HG 泄露

- **原理**：Mercurial（HG）版本控制遗留 `.hg` 目录，保存变更记录与文件版本，可被还原出源码。
- **典型路径**：`/.hg/store/`、`/.hg/requires`、`/.hg/dirstate`。
- **工具**：`hg extractor`、`dvcs-ripper`（`rip-hg.pl`）。
- **步骤**：
  1. 探测 `/.hg/` 目录；
  2. 用对应工具下载并还原 HG 仓库历史；
  3. 读取历史源码，定位密钥、flag 或后门。
- **Flag**：`________`

---
