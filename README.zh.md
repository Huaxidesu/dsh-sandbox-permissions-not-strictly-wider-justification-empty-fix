# dsh-sandbox-permissions-not-strictly-wider-justification-empty-fix

[English](README.md) | 中文

一个 DSH 插件，修复 `sandbox_permissions` 和 `justification` 字段在 `pwsh`、`bash`、`fs`（write/edit）、`dsh-sandbox` 四个工具中的两个相关 bug。

> **本 fork（`Huaxidesu/…`）修的是补丁引擎本身。** 上游 `1.0.7` 对 `dsh-tool-bash` **一个补丁都没打上**，并且让 `dsh-tool-pwsh`/`dsh-tool-fs` 引用了**未 import** 的 `WIDER_MODES`——等于把"没修好"变成"每次都报 `ReferenceError`"。详见下文 [Fork 改动](#fork-改动)。

## Bug 描述

当会话已经是 `danger-full-access` 模式时，可能触发两个错误：

1. **空 justification**：模型发送 `justification: ""`（空字符串），触发 `validateEscalationArgs` 抛出 `invalid justification: expected a non-empty sentence`
2. **no-op 升级**：模型发送 `sandbox_permissions: "danger-full-access"`（与当前模式相同），触发 `approveEscalation` 抛出 `sandbox escalation to "X" is not strictly wider`

这是第 4 次独立报告（[GitHub #3519](https://github.com/deepseek-ai/deepseek-harness/discussions/3519) → [#4359](https://github.com/deepseek-ai/deepseek-harness/discussions/4359) → [#4383](https://github.com/deepseek-ai/deepseek-harness/discussions/4383) → [#4412](https://github.com/deepseek-ai/deepseek-harness/discussions/4412)），影响所有使用非默认模型的会话。

## 修复方案

两层防御：

1. **Schema 描述**：更新为明确说明 same-mode retry 是 no-op，减少模型发送空字段的倾向
2. **运行时归一化**：在每个工具的 execute/resolvePolicy 入口添加归一化逻辑，当请求的模式不比当前模式更宽时清除升级参数

真正的提权不受影响：`workspace-write → danger-full-access` 仍然会请求批准。被丢掉的只是无法扩权的请求（同级或降级）。

## Fork 改动

上游 `1.0.7` 的补丁引擎锚点已与 DSH 工具源码对不上，多个操作**静默失败**：

| 问题 | 上游的实际后果 | 本 fork 的修法 |
|---|---|---|
| `dsh-tool-bash` 的锚点全部失效（import 行、`validateBashArgs` 签名、schema 文本） | **bash 从未被打补丁**——最容易踩坑的工具一直是坏的 | 按真实源码重写锚点；归一化改为对既有 `standingPolicy` 行做 `insertAfter` |
| `dsh-sandbox` 用 `replaceRange` 从函数签名开始删 | 整行 `async function approveEscalation(request, approval) {` **被删掉**，留下裸 `return` → `SyntaxError: Illegal return statement`，模块根本加载不了 | 换成新的 `replaceLineWithBlock` 操作，**只**替换抛错那一行，保留函数签名 |
| `index.js` 在 ES module 里用了 `require('node:child_process')` | `ReferenceError` 直接打断 `checkAndPatch`，宣称的**自动修复从未真正跑过** | 删掉多余的 `require`（`execSync` 顶部早就 import 了） |
| `pwsh`/`fs` 归一化插进去了，但 import 锚点没命中 | `WIDER_MODES` **没有 import** → 每次调用都 `ReferenceError` | 修正 import 锚点（真实行里是 `sandboxPermissionsDescription`，不是 `canonicalPath`） |
| 三个文件都按字面量去改 `sandbox_permissions` 描述 | 那段文本由 `dsh-sandbox` 的 `sandboxPermissionsDescription()` 生成，三个操作全是空转 | 改为在 `dsh-sandbox` 里改那个共享函数，一处覆盖全部 |
| `justification` 描述锚点没命中 | 描述陈旧，模型照样倾向于发空字段 | 锚点更新为真实文本（含 "Use the language…" 那句） |
| `index.js` 在空数组守卫之前就解引用 `baseDirs[0]` | 找不到 `@deepseek-ai` 目录时直接崩 | 守卫移到解引用之前 |

本 fork 已从干净状态验证：

- `patch.js debug` → 四个文件 **11/11** 个操作全部命中。
- 四个模块逐一 import 成功（无 `SyntaxError`）。
- `approveEscalation` 行为：同级与降级请求**返回**当前模式；真正的提权仍然**抛出**"requires approval"。

> **为什么 `dsh-sandbox` 那个操作最关键。** 原代码本来就有 `mode === effectiveMode` 短路，但 `danger-full-access` 在 `WIDER_MODES` 里没有键，于是 `(WIDER_MODES[effectiveMode] ?? [])` 为空、`.includes(mode)` 为 `false`——每次都掉进 throw。把那个 throw 改成 return 就是全部修复，而且**绝不能动函数签名**。

## 工作原理

- **安装**（`dsh plugin add`）：插件安装到 profile 目录，Cordis 注入动态插件行
- **首次加载**：`index.js` 的 `apply()` 函数运行 `patch.js apply`，备份原始文件并应用所有修改。此过程在首次加载时自动完成
- **自动修复**：每次客户端启动/重启时，插件检查 patch 是否仍然有效。如果 patch 丢失（如桌面端更新后），自动重新应用
- **多目标**：插件检测 DSH_HOME 和桌面端安装目录。如果硬链接已断开（如桌面端更新后），同时修改两端
- **卸载**（`dsh plugin remove`）：`preuninstall` 脚本运行 `patch.js restore`，从备份恢复所有原始文件

## 安装

```powershell
dsh plugin --profile web add dsh-sandbox-permissions-not-strictly-wider-justification-empty-fix@latest
```

## 卸载

**步骤 1**：从备份恢复原始文件：

```powershell
cd $env:DSH_HOME\profiles\web\node_modules\dsh-sandbox-permissions-not-strictly-wider-justification-empty-fix
node scripts/patch.js restore
```

此命令使用存储在 `$env:DSH_HOME\backups\dsh-sandbox-permissions-not-strictly-wider-justification-empty-fix\` 中的备份，将四个工具文件（`dsh-sandbox`、`dsh-tool-pwsh`、`dsh-tool-bash`、`dsh-tool-fs`）恢复到原始状态。

**步骤 2**：移除插件：

```powershell
dsh plugin --profile web remove dsh-sandbox-permissions-not-strictly-wider-justification-empty-fix
```

> **备份机制说明**：插件首次应用 patch 时，会将原始文件复制到 `DSH_HOME\backups\dsh-sandbox-permissions-not-strictly-wider-justification-empty-fix\`（插件目录之外）。即使插件被移除，备份仍然保留，因此随时可以恢复。

## 修改文件清单

| 文件 | 修改内容 |
|------|----------|
| `dsh-sandbox/lib/index.js` | `approveEscalation`：throw → return effectiveMode；`sandboxPermissionsDescription`：说明同级重试是 no-op |
| `dsh-tool-pwsh/lib/index.js` | import `WIDER_MODES`、execute 归一化、`justification` 描述 |
| `dsh-tool-bash/lib/index.js` | import `WIDER_MODES`、execute 归一化、`justification` 描述 |
| `dsh-tool-fs/lib/index.js` | import `WIDER_MODES`、resolvePolicy 归一化、`justification` 描述 |

## 验证补丁

```powershell
cd $env:DSH_HOME\profiles\<profile>\node_modules\dsh-sandbox-permissions-not-strictly-wider-justification-empty-fix
node scripts/patch.js status   # 各文件是否含 MARKER
node scripts/patch.js debug    # 干跑：锚点还对得上吗
node scripts/patch.js apply    # 真正打补丁
node scripts/patch.js restore  # 还原到原始状态
```

`debug` 每个操作打一行。出现 `✗ … 锚点=0 / 行 未找到` 说明你跑的 DSH 版本把那行挪走了——引擎会跳过它，**对应的修复不会生效**。`apply` 是幂等的：已打过的操作会报 `已是目标状态`。

`apply` 之后必须**重启 DSH**：这四个文件在启动时加载，就地改写不会对运行中的会话生效。

## 兼容性

- 兼容最新 `dsh-std` 插件元协定
- 不与其他插件冲突（仅修改工具实现文件）
- 桌面端和 WebUI 均支持（修改 DSH_HOME，与桌面端硬链接）
- 锚点按 DSH `0.2.2` 的工具源码编写；DSH 升级后请重跑 `patch.js debug`（见[验证补丁](#验证补丁)）

## 许可证

MIT
