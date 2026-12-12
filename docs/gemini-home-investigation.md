**GEMINI_CLI_HOME 调查报告**

调查日期为 2026-12-12。静态检查覆盖本机安装的 Antigravity CLI 1.5.22，以及缓存包中的 Antigravity 2.37.0、Antigravity IDE 2.8.0 和 Gemini CLI 0.71.1。

| 组件 | 已确认的目录逻辑 |
| --- | --- |
| Antigravity | `app.asar` 中的 `dist/paths.js` 使用 `os.homedir()/.gemini/<应用名>`，共享设置位于 `~/.gemini/config/config.json`。 |
| Antigravity IDE | 已检查的前端和扩展代码使用 home 下的 `.gemini`，CLI 下载位置为 `~/.gemini/bin/agy`。 |
| Antigravity CLI | 原生目录函数默认将 `.gemini` 拼接到 `os.UserHomeDir()`。上述 Antigravity 组件的已检查代码和二进制中均未发现 `GEMINI_CLI_HOME` 字面引用。 |
| Gemini CLI | 主存储逻辑将 `GEMINI_CLI_HOME` 作为替代 home，再追加 `.gemini`。启动器却直接从该变量指定的目录读取 `settings.json`，用于检查 `advanced.autoConfigureMemory`。 |

Gemini CLI 0.71.1 的两处实现存在路径语义差异。将变量设为 `~/.local/share/gemini` 会使主存储落到其下的 `.gemini` 子目录，设为 `$HOME` 则会使启动器读取 `~/settings.json`。取消设置后，两处均使用 `~/.gemini`。

最终配置移除 `GEMINI_CLI_HOME`，通过已有符号链接 `~/.gemini -> ~/.local/share/gemini` 统一数据位置，并从当前 systemd 用户服务环境中清除旧值。既有终端和应用的环境随进程重启更新。

结论适用于上述版本与检查范围。目录推导来自打包代码和原生函数反汇编，动态构造的变量引用及其他版本仍需另行核对。
