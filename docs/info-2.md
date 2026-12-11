# PHPINFO

- **原理**：`phpinfo()` 页面泄露 PHP 版本、已加载模块、环境变量、`DOCUMENT_ROOT`、临时目录、Cookie 等大量服务器信息，可用于进一步攻击；有时配合文件上传 / 会话文件泄露 getshell。
- **常见路径**：`/phpinfo.php`、`/info.php`、`/test.php`、`/pi.php`、`/php.php`。
- **可关注的关键信息**：
  - PHP 版本、`disable_functions`、`open_basedir`；
  - `DOCUMENT_ROOT`、`upload_tmp_dir`、Session 保存路径；
  - 环境变量中的 `PATH`、`HOSTNAME`；
  - 已开启的扩展（gd、curl、zip、mysqli 等）。
- **步骤**：
  1. 爆破 / 猜测常见 phpinfo 页面路径；
  2. 通读信息，判断可利用的扩展与受限函数；
  3. 结合上传点、Session 文件或日志文件，把临时文件变成可执行脚本；
  4. 利用信息泄露得到后台路径、数据库账号或直接拿到 flag。
- **Flag**：`________`
