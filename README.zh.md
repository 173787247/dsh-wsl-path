# dsh-wsl-path

> **DSH 0.4.0-alpha.1：** 已适配 DeepSeek Harness `0.4.0-alpha.1`（`engines.dsh: ^0.4.0-alpha.1`）。
> **套件安装：** 见 [dsh-wsl-kit](https://github.com/173787247/dsh-wsl-kit)。推荐 `KIT_SET=daily` | `llm` | `github` | `full`。故障树：[TROUBLESHOOTING.zh.md](https://github.com/173787247/dsh-wsl-kit/blob/master/docs/TROUBLESHOOTING.zh.md)。


DeepSeek Harness 工具：**`path_convert`** — 在 Linux（`/home`、`/mnt/c`）与 Windows（`C:\`、`\\wsl$\`）路径之间互转，并附带 `/mnt/c` 注意点。

属于 **[dsh-wsl-kit](https://github.com/173787247/dsh-wsl-kit)**。

[English → README.md](./README.md)

## 在套件里的位置

在 WSL 路径和 Windows 路径之间互转，包括 /mnt 前缀。

```mermaid
flowchart LR
  agent["dsh agent"] --> tool["path_convert"] --> paths["WSL 路径对比 Windows 路径"]
```

整套关系图和版本快照：[dsh-wsl-kit 中文说明](https://github.com/173787247/dsh-wsl-kit/blob/master/README.zh.md)。本插件是 **0.2.0**（daily，也在 llm）。不要把那份总表抄进本 README。


---
## 兼容性

| 项 | 值 |
|----|----|
| **插件** | `dsh-wsl-path` **0.2.0** |
| **最低 dsh** | ≥ **0.4.0-alpha.1**（Windows 中继 `:3081` 一次性 `?token=`） |
| **最新验证** | 以 [dsh-wsl-kit 兼容性](https://github.com/173787247/dsh-wsl-kit#compatibility-2026-09) 为准（当前 **`0.4.0-alpha.1`**）— 套件唯一真源 |
| **套件档位** | `daily`（亦含于 `github` / `full`；fetch+net 亦在 `llm`） |
| **云端 Flash** | settings / `llm-deepseek` 使用 **`deepseek-flash`**（V4.1 Flash）；本插件不配置模型 id |
| **Agent Teams** | dsh rc.2 由核心支持（具名子代理 + 共享任务板）；旧实验 profile 已退役。本插件不依赖 |

套件版本地板：[`check-plugin-versions.sh`](https://github.com/173787247/dsh-wsl-kit/blob/master/scripts/check-plugin-versions.sh)。故障树：[TROUBLESHOOTING.zh.md](https://github.com/173787247/dsh-wsl-kit/blob/master/docs/TROUBLESHOOTING.zh.md)。

## 为什么需要

Agent 和人经常把 `/mnt/c/Users/...` 与 `C:\Users\...` 混用，或需要 `\\wsl$\Ubuntu\home\...` 给 Windows 程序用。本工具做转换，并说明 **drvfs 与 Linux 文件系统** 的取舍（CRLF、chmod、git）。

Windows 盘（drvfs）上慎用 chmod / 重型 git；日常开发优先 Linux 家目录。

## 工具

| 参数 | 默认 | 含义 |
|------|------|------|
| `path` | （必填） | 绝对 Linux 或 Windows 路径 |
| `direction` | `auto` | `auto` / `toWindows` / `toLinux` |

## 安装

```sh
dsh plugin --profile web add github:173787247/dsh-wsl-path
```

## 配置

```yaml
- id: dsh-wsl-path
  name: dsh-wsl-path
  config: {}
```

## 测试

```sh
npm test
```

## 许可

MIT
