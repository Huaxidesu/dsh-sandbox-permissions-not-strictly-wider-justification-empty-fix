# 在另一台机器上换成修复版插件

> 适用：同环境（Windows + DSH Desktop）但装的是**旧版** `dsh-sandbox-permissions-not-strictly-wider-justification-empty-fix@1.0.7`。
> 目标：换成 `Huaxidesu` fork 的 **1.0.8**，即修好补丁引擎的版本。

---

## 0. 先搞清楚：旧版可能已经把你的 DSH 改坏了

这不是危言耸听，请**先检查**再决定要不要装新版。

旧版 `1.0.7` 的 bug：它用一个 `replaceRange` 操作，从 `async function approveEscalation(request, approval) {` 这一行**开始删**，一路删到 `throw` 行。结果**函数签名被一起删掉**，留下一个裸 `return` 悬在模块顶层。

后果：

```text
SyntaxError: Illegal return statement
```

`dsh-sandbox` 是**沙箱服务本体**。它加载失败 ⇒ 沙箱服务不存在 ⇒ bash / pwsh / fs 全部工具连带失效。

### 检查你的机器是否已中招

PowerShell 里跑：

```powershell
$f = "$env:USERPROFILE\.dsh\profiles\node_modules\@deepseek-ai\dsh-sandbox\lib\index.js"
if (-not (Test-Path $f)) {
  "找不到 dsh-sandbox，确认 profile 名是否正确"
} else {
  $hasSig  = Select-String -Path $f -Pattern 'async function approveEscalation' -Quiet
  $patched = Select-String -Path $f -Pattern 'dsh-sandbox-permissions-not-strictly-wider' -Quiet
  $isFixed = Select-String -Path $f -Pattern 'includes\(mode\)\) return effectiveMode' -Quiet

  "有函数签名    : $hasSig"
  "打过补丁      : $patched"
  "是修复版补丁  : $isFixed"
  ""

  if ($patched -and -not $hasSig) {
    "==> 已损坏（旧版 1.0.7 删掉了函数签名）！必须先做第 1 步恢复"
  } elseif ($isFixed) {
    "==> 已经是修复版，无需重装"
  } elseif (-not $patched) {
    "==> 干净未打补丁，直接跳到第 2 步"
  } else {
    "==> 打过旧版补丁（未损坏），按第 2 步卸载后装新版"
  }
}
```

三种判断依据：

- **有函数签名 = False 但打过补丁** → 旧版删签名导致损坏，走第 1 步。
- **是修复版补丁 = True** → 已经是好的，不用动。
- **打过补丁但 `isFixed = False`** → 旧版补丁（`throw` 还在），卸载重装即可，不需恢复。

---

## 1. （仅当中招时）先把 DSH 恢复干净

`dsh-sandbox` 是个 junction，真实文件在 npm 的 `_npx` 缓存里。最稳的恢复方式是**从 npm 重新下载同版本原包**。

```powershell
# 1. 确认你当前的版本号
$pkg = "$env:USERPROFILE\.dsh\profiles\node_modules\@deepseek-ai\dsh-sandbox\package.json"
$ver = (Get-Content $pkg -Raw | ConvertFrom-Json).version
"当前版本: $ver"

# 2. 下载并解压原包到临时目录
$work = "$env:TEMP\dsb-restore"
Remove-Item $work -Recurse -Force -ErrorAction SilentlyContinue
New-Item -ItemType Directory -Path $work -Force | Out-Null
$url = "https://registry.npmjs.org/@deepseek-ai/dsh-sandbox/-/dsh-sandbox-$ver.tgz"
Invoke-WebRequest -Uri $url -OutFile "$work\pkg.tgz"
tar -xzf "$work\pkg.tgz" -C $work

# 3. 覆盖回原位置（junction 会跟随）
$target = (Get-Item "$env:USERPROFILE\.dsh\profiles\node_modules\@deepseek-ai\dsh-sandbox").Target
Copy-Item "$work\package\lib\index.js" (Join-Path $target "lib\index.js") -Force

# 4. 验证函数签名回来了
Select-String -Path (Join-Path $target "lib\index.js") -Pattern 'async function approveEscalation' -Quiet
```

最后一行应输出 `True`。

> 如果你之前用的是 `1.0.7` 且已经损坏，**先做完这一步再装新版**。新版虽然不会再删签名，但它是"把 throw 改成 return"，如果函数头本来就没了，补丁也修不回来。

---

## 2. 卸载旧版

```powershell
dsh plugin --profile <你的 profile> remove dsh-sandbox-permissions-not-strictly-wider-justification-empty-fix
```

`<你的 profile>` 换成实际名（常见是 `desktop` 或 `web`）。不确定就先列出：

```powershell
Get-ChildItem "$env:USERPROFILE\.dsh\profiles" -Directory | Select-Object Name
```

> 卸载会触发插件的 `restore`，把四个工具文件还原成备份里的样子。**这也是为什么第 1 步很重要**：如果你的备份是在损坏之后才建立的，`restore` 只会把坏文件写回去。所以中招的机器务必走第 1 步。

---

## 3. 从 GitHub 装修复版

```powershell
dsh plugin --profile <你的 profile> add "github:Huaxidesu/dsh-sandbox-permissions-not-strictly-wider-justification-empty-fix#main"
```

如果上面的写法在你的 DSH 版本里不认，改用 **git URL**：

```powershell
dsh plugin --profile <你的 profile> add "git+https://github.com/Huaxidesu/dsh-sandbox-permissions-not-strictly-wider-justification-empty-fix.git"
```

### 为什么必须指定 fork 而不装 npm 上的

- npm 上的 `1.0.7` 就是坏的那个版本。
- fork 的版本号是 `1.0.8`，且指定了 `#main`，能确保拿到修复提交（`5b1bad6`）。

---

## 4. 验证补丁真的打上了

这一步**不能跳过**。上一轮就是只看了"补丁执行成功"、没看"打完的文件还能不能加载"，才让 `SyntaxError` 潜伏了一整轮。

### 4.1 确认四文件都有标记

```powershell
$base = "$env:USERPROFILE\.dsh\profiles\node_modules\@deepseek-ai"
foreach ($f in @('dsh-sandbox','dsh-tool-pwsh','dsh-tool-bash','dsh-tool-fs')) {
  $p = "$base\$f\lib\index.js"
  $m = (Select-String -Path $p -Pattern 'dsh-sandbox-permissions-not-strictly-wider' -AllMatches).Matches.Count
  $sig = if ($f -eq 'dsh-sandbox') { (Select-String -Path $p -Pattern 'async function approveEscalation' -Quiet) } else { 'n/a' }
  "$f : MARKER=$m signature=$sig"
}
```

期望：四个 `MARKER` 都 **≥1**，且 `dsh-sandbox` 的 `signature=True`。

### 4.2 确认模块真能加载（关键）

```powershell
$f = "$env:TEMP\check.mjs"
@'
import { writeFileSync } from 'node:fs';
const base = 'file:///' + process.env.USERPROFILE.replace(/\\/g,'/') + '/.dsh/profiles/node_modules/@deepseek-ai/';
const out = [];
for (const n of ['dsh-sandbox','dsh-tool-pwsh','dsh-tool-bash','dsh-tool-fs']) {
  try { const m = await import(base + n + '/lib/index.js'); out.push('OK   ' + n + ' (' + Object.keys(m).length + ' exports)'); }
  catch (e) { out.push('FAIL ' + n + ': ' + e.message); }
}
const { approveEscalation } = await import(base + 'dsh-sandbox/lib/index.js');
try {
  const v = await approveEscalation(
    { requestedMode:'danger-full-access', effectiveMode:'danger-full-access', justification:'retry', subject:'command' }, {});
  out.push('BEHAVIOUR same-mode -> RETURN ' + JSON.stringify(v));
} catch (e) { out.push('BEHAVIOUR same-mode -> THROW ' + e.message); }
writeFileSync(process.env.TEMP + '\\check_out.txt', out.join('\n'));
'@ | Set-Content -Path $f -Encoding UTF8

# 用 DSH 自带的 Electron 当 node 跑
$exe = "$env:LOCALAPPDATA\Programs\DSH NEXT\DSH NEXT.exe"
$env:ELECTRON_RUN_AS_NODE = "1"
& $exe $f
Start-Sleep -Milliseconds 2000
Get-Content "$env:TEMP\check_out.txt"
```

**期望输出**：四行 `OK`，最后一行：

```
BEHAVIOUR same-mode -> RETURN "danger-full-access"
```

如果出现 `FAIL ... Illegal return statement`，说明 `dsh-sandbox` 又坏了 —— 回到第 1 步。

### 4.3 用插件自带的 debug 看锚点

```powershell
$plug = "$env:USERPROFILE\.dsh\profiles\<profile>\node_modules\dsh-sandbox-permissions-not-strictly-wider-justification-empty-fix"
$env:ELECTRON_RUN_AS_NODE = "1"
& "$env:LOCALAPPDATA\Programs\DSH NEXT\DSH NEXT.exe" "$plug\scripts\patch.js" debug
```

期望 **11 个操作全部 `✓`**。出现 `✗ … 行未找到` 说明你的 DSH 版本把源码行挪走了，那个修复不会生效。

---

## 5. 重启 DSH

```text
完全退出 DSH 应用（不是关窗口），再重新打开。
```

这四个工具文件在启动时加载，就地改写对运行中的会话无效。

---

## 6. 重启后最终确认

```powershell
$base = "$env:USERPROFILE\.dsh\profiles\node_modules\@deepseek-ai"
foreach ($f in @('dsh-sandbox','dsh-tool-pwsh','dsh-tool-bash','dsh-tool-fs')) {
  $p = "$base\$f\lib\index.js"
  $m = (Select-String -Path $p -Pattern 'dsh-sandbox-permissions-not-strictly-wider' -AllMatches).Matches.Count
  "$f : MARKER=$m"
}
```

四个都是 `MARKER≥1` 即完成。然后跑第 4.2 步的加载检查，确认 `RETURN "danger-full-access"`。

---

## 故障排查

| 现象 | 原因 | 处理 |
|---|---|---|
| `SyntaxError: Illegal return statement` | 旧版 `1.0.7` 删掉了函数签名 | 走第 1 步从 npm 重下原包 |
| `Cannot find module '@deepseek-ai/dsh-sandbox'` | 插件装到了错的 profile | 确认 `--profile` 名字与 `$env:DSH_PROFILE` 一致 |
| `pnpm` 说已是最新、没换版本 | 版本号没变被判定为已满足 | fork 已升到 `1.0.8`；若仍如此，先 `remove` 再 `add` |
| `debug` 全是 `✗ 行未找到` | DSH 版本与锚点不匹配 | 你的 DSH 源码与 `0.2.2` 差异较大，需要按真实源码调锚点 |
| 补丁打了但行为没变 | 没重启 | 完全退出应用再开 |
| 四个 MARKER 正常，但仍报"被拦截" | **不是沙箱问题** | DSH 附在错误后的 `File sandbox:` 只是环境说明；`danger-full-access` 下沙箱不启动 |

### 关于最后一行的常见误判

很多人把错误信息末尾的这段当成报错：

```text
File sandbox: danger-full-access
```

它只是**环境说明**（当时沙箱模式是什么），不是错误内容。`danger-full-access` 下 `confine()` 根本不会被调用。

例如 `Identifier 'txt' has already been declared` 这类错误，完全是 JavaScript 语法问题（`const` 同作用域重名），跟沙箱一点关系都没有。

---

## 参考

- Fork 仓库：<https://github.com/Huaxidesu/dsh-sandbox-permissions-not-strictly-wider-justification-empty-fix>
- 上游：<https://github.com/yajiangandchenchen/dsh-sandbox-permissions-not-strictly-wider-justification-empty-fix>
- 修复提交：`42b92fe`（补丁引擎锚点）+ `5b1bad6`（保留函数签名）
- 本 fork 修复清单见仓库 `README.md` 的 **Fork changes** 一节
