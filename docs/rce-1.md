# eval 执行

- **原理**：PHP 中 `eval()` 把字符串当作 PHP 代码执行；若传入参数可控，即可注入任意 PHP 语句。
- **常见危险函数**：`eval`、`assert`、`preg_replace`（`/e` 修饰符）、`create_function`、`array_map`、`call_user_func`。
- **典型 payload**：
  - 执行命令：`phpinfo();`、`system('id');`、`system('cat /flag');`
  - 读文件：`highlight_file('/flag');`、`readfile('/flag');`、`show_source('/flag');`
  - 输出目录：`print_r(scandir('./'));`
- **步骤**：
  1. 定位进入 `eval` 等执行函数的可控参数；
  2. 先测试 `phpinfo()` / `system('id')` 确认可执行；
  3. 用 `scandir` / `glob` 列目录，定位 flag 文件；
  4. `system` / `cat` / `highlight_file` 读取 flag。
- **Flag**：`________`
