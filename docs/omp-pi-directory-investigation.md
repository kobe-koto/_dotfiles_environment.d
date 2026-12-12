**OMP 与 Pi 目录隔离调查报告**

调查日期为 2026-12-12。检查覆盖本机 OMP 19.4.3-1 的打包代码及对应 v19.4.3 源码，以及 Pi Coding Agent 发布包 `@mariozechner/pi-coding-agent` 0.73.1、`@earendil-works/pi-coding-agent` 1.10.0。本机当前通过 `omp` 启动 OMP，Pi 的结论来自发布包静态检查。

OMP 默认 profile 与 Pi 都读取 `PI_CODING_AGENT_DIR`。OMP 的命名 profile 会自行构造 agent 路径，忽略该变量传入的覆盖值，因此采用下面三个变量完成目录隔离。[OMP 目录解析](https://github.com/can1357/oh-my-pi/blob/v19.4.3/packages/utils/src/dirs.ts#L393-L399)

| 变量 | 配置值 | 作用 |
| --- | --- | --- |
| `PI_CONFIG_DIR` | `.local/share/omp` | OMP 基础配置根目录，相对于 `$HOME`，对应原 `~/.omp`。 |
| `OMP_PROFILE` | `main` | OMP 选择命名 profile，agent 路径派生为 `<基础根目录>/profiles/main/agent`。 |
| `PI_CODING_AGENT_DIR` | `$XDG_DATA_HOME/pi` | Pi 直接使用的 agent 根目录，对应原 `~/.pi/agent`。 |

在当前 XDG 默认值下，OMP agent 路径为 `~/.local/share/omp/profiles/main/agent`，Pi agent 路径为 `~/.local/share/pi`。Pi 的用户级配置、凭据和资源集中在 agent 目录内，`~/.pi` 承担默认父目录的作用。默认会话路径随 agent 目录派生为 `~/.local/share/pi/sessions/<编码后的工作目录>/`。项目级 `.pi/settings.json`、`.pi/extensions/` 等由项目目录定位。[OMP 根目录构造](https://github.com/can1357/oh-my-pi/blob/v19.4.3/packages/utils/src/dirs.ts#L124-L143) · [Pi 配置布局](https://github.com/earendil-works/pi/blob/v1.10.0/packages/coding-agent/docs/configuration.md) · [Pi 会话目录](https://github.com/earendil-works/pi/blob/v1.10.0/packages/coding-agent/src/core/session-manager.ts)

使用时需考虑以下行为。

- OMP 的选择优先级为 `--profile`、`OMP_PROFILE`、`PI_PROFILE`。空值和 `default` 选择默认 profile，并恢复默认 profile 的 agent 目录覆盖规则。[CLI 选择逻辑](https://github.com/can1357/oh-my-pi/blob/v19.4.3/packages/coding-agent/src/cli.ts#L491-L506) · [profile 规范化](https://github.com/can1357/oh-my-pi/blob/v19.4.3/packages/utils/src/dirs.ts#L73-L105)
- OMP 激活命名 profile 时会将自身进程的 `PI_CODING_AGENT_DIR` 回写为该 profile 的 agent 目录。从 OMP 内启动 Pi 时，应为该次启动显式设置 `PI_CODING_AGENT_DIR="$XDG_DATA_HOME/pi"`。[环境变量回写](https://github.com/can1357/oh-my-pi/blob/v19.4.3/packages/utils/src/dirs.ts#L678-L708)
- OMP 的 data、state、cache 路由分别取决于 `$XDG_*_HOME/omp/profiles/main` 的存在性。Pi 的 agent 目录仍集中容纳配置和数据。本方案完成根目录重定位与应用隔离，完整的 XDG 分类还取决于各自的数据布局。[OMP XDG 路由](https://github.com/can1357/oh-my-pi/blob/v19.4.3/packages/utils/src/dirs.ts#L393-L464)

本机既有 OMP 默认 profile 数据位于 `~/.local/share/omp/agent`。此次选择的 `main` 是新 profile，首次运行将从 `~/.local/share/omp/profiles/main/agent` 读取配置。

验证通过 systemd 环境生成器确认三个变量的展开值，并执行 OMP v19.4.3 的目录解析代码及两个 Pi 发布包的目录函数，确认各自的 agent 路径与 Pi 默认 sessions 根目录。systemd 用户服务环境已同步这三个值，新启动的用户服务即可继承，终端和桌面应用可在重新登录后继承更新后的环境。
