> 本文由 [边界云加速](https://www.bianjiehub.com/) 整理，更新于 2026-11-28。

# sing-box check 配置检查与返回码判断教程

**一句话结论：**`sing-box check` 用于读取并初始化配置，以便提前发现配置文件、字段或组件初始化错误；判断命令是否成功时，应结合终端输出和操作系统实际返回码，不要只根据“没有明显提示”或某一条日志下结论。

## 适用场景

本文只处理一个命令：`sing-box check`。它适合以下情况：

- 修改 JSON 配置后，想在启动服务前先检查配置是否能够被 sing-box 读取。
- 将订阅内容转换为 sing-box 配置后，想排查字段拼写、对象层级或出站标签问题。
- Windows、macOS 或 Linux 上手动运行 sing-box，启动失败但暂时不清楚错误来自哪里。
- 使用客户端导入配置后，怀疑客户端内置核心版本与配置字段不兼容。
- 在脚本或自动化任务中，需要根据命令返回码判断检查成功还是失败。

官方配置文档将 `check` 列为 sing-box 的配置命令之一；同一页面还列出 `format` 和 `merge` 等命令。文档只说明 `check` 的命令形式，并没有在该页面给出一个可供所有版本、所有平台直接套用的错误码表。因此，本文不把某个数字错误码扩展成未核实的“错误类型对照表”，而是提供可复现的返回码观察方法。([sing-box.sagernet.org](https://sing-box.sagernet.org/configuration/))

## 一、准备配置文件

先将需要检查的配置保存为本地 JSON 文件，例如文件名为 `config.json`。文件名不是 sing-box 固定要求，实际使用时可以替换为已经存在的配置文件名。

一个只用于演示结构的最小文件可以写成：

```json
{}
```

这个文件只能用于说明命令调用方式，不代表完整的代理运行配置。真实配置通常还会包含入站、出站、路由、DNS 或其他配置对象。不要为了通过检查而删除真实配置中的必要字段，也不要把订阅地址、访问令牌、UUID、密码和私钥发布到公开日志或工单中。

如果配置来自边界云加速订阅，建议先将客户端导出的本地副本保存好，再对副本执行检查；不要直接覆盖原始订阅文件，以免后续无法比较修改前后的差异。

## 二、执行 sing-box check

在终端中进入配置文件所在目录，然后执行：

```bash
sing-box check -c config.json
```

其中：

- `sing-box` 是可执行文件名称；如果文件不在系统 `PATH` 中，应改用实际路径。
- `check` 表示执行配置检查命令。
- `-c config.json` 指定要读取的配置文件。

官方 sing-box 命令实现中，`check` 命令会读取配置并调用核心实例创建逻辑；如果初始化过程中返回错误，命令会将错误交给致命错误处理流程。换句话说，它不只是对文件做简单的 JSON 括号检查，还可能在读取配置后继续发现出站、路由或其他组件初始化阶段的问题。([github.com](https://github.com/SagerNet/sing-box/blob/testing/cmd/sing-box/cmd_check.go))

如果终端显示了具体错误，应优先从错误信息中提取以下内容：

1. 出错对象所在的位置，例如某个 inbound、outbound 或 route 条目。
2. 出错字段名称，例如字段不存在、字段类型不匹配或值不被接受。
3. 出错原因，例如缺少必填值、引用了不存在的标签，或组件初始化失败。
4. 错误是否来自配置文件路径、权限或外部资源，而不是 JSON 内容本身。

不要只截取最后一行。完整错误上下文通常比单独的 `FATAL`、`error` 或 `invalid` 更有帮助。

## 三、用返回码判断检查结果

只看屏幕输出容易受到终端、客户端包装层或日志格式影响。更可靠的方法是执行命令后立即读取当前 shell 的返回码。

### Linux 和 macOS

```bash
sing-box check -c config.json
status=$?
printf 'sing-box check 返回码: %s\n' "$status"
```

如果希望在脚本中让失败结果继续向上层传递，可以写成：

```bash
sing-box check -c config.json
status=$?

if [ "$status" -eq 0 ]; then
  echo "配置检查命令已成功返回"
else
  echo "配置检查命令失败，返回码为 $status" >&2
fi

exit "$status"
```

这里的重点是“读取实际返回码”，而不是预先假定某个失败场景一定对应某个数字。sing-box 的命令入口在执行过程中遇到错误时会调用 `log.Fatal`；Go 标准库文档说明，`log.Fatal` 在输出日志后调用 `os.Exit(1)`。因此，按照当前官方源码和 Go 标准库语义，错误路径可以观察到非零退出结果，常规错误路径的退出状态为 `1`；但如果进程因信号、运行环境或其他异常终止，则不能简单套用普通配置错误的判断。([github.com](https://github.com/SagerNet/sing-box/blob/testing/cmd/sing-box/cmd_check.go))

### Windows PowerShell

```powershell
sing-box.exe check -c config.json
$status = $LASTEXITCODE
Write-Output "sing-box check 返回码: $status"
```

也可以根据返回码让脚本明确失败：

```powershell
sing-box.exe check -c config.json
$status = $LASTEXITCODE

if ($status -eq 0) {
    Write-Output "配置检查命令已成功返回"
} else {
    Write-Error "配置检查命令失败，返回码为 $status"
}

exit $status
```

PowerShell 中应读取 `$LASTEXITCODE`，不要使用表示 PowerShell 命令异常的 `$?` 来替代外部程序返回码。两者表达的对象不同：本文要判断的是 `sing-box.exe` 这个外部进程返回了什么状态。

### Windows 命令提示符

```bat
sing-box.exe check -c config.json
set "status=%ERRORLEVEL%"
echo sing-box check 返回码: %status%
exit /b %status%
```

如果命令执行前后夹杂了其他命令，应在 `sing-box.exe` 执行后立即读取 `%ERRORLEVEL%`，否则后续命令可能改变你想观察的状态。

## 四、根据结果进行排查

### 1. 命令找不到

如果终端提示找不到 `sing-box` 或 `sing-box.exe`，这通常表示可执行文件不在当前目录，也不在系统 `PATH` 中。先确认文件名、当前目录和实际安装位置，再使用绝对路径执行。例如 Windows 可以使用：

```powershell
& "C:\Tools\sing-box\sing-box.exe" check -c "C:\Configs\config.json"
$status = $LASTEXITCODE
Write-Output "返回码: $status"
```

路径示例中的目录必须替换为电脑上真实存在的路径，不要把示例路径原样复制到生产环境。

### 2. 配置文件无法读取

如果错误指向文件不存在、权限不足或路径错误，应先确认文件确实存在，并确认当前用户有读取权限。Linux 和 macOS 可以执行：

```bash
ls -l config.json
```

Windows PowerShell 可以执行：

```powershell
Get-Item .\config.json
```

这一步的目标是区分“sing-box 无法读取文件”和“sing-box 读取文件后发现内容不合法”。两类问题的处理方式不同。

### 3. JSON 语法错误

常见原因包括多余逗号、缺少引号、括号不匹配，以及把注释直接写入不接受注释的 JSON 文件。可以先用编辑器的 JSON 校验功能定位行列，再重新执行 `sing-box check`。

不要因为编辑器提示 JSON 格式正确，就认为 sing-box 一定能运行。编辑器通常只能验证 JSON 语法，而 sing-box 还需要根据自身配置结构初始化具体组件。

### 4. 字段或类型错误

例如某个字段要求数组，却写成字符串；要求布尔值，却写成 `"true"`；要求数字，却写成带引号的文本。这类错误需要回到当前使用的 sing-box 官方配置文档核对字段定义。不同核心版本支持的字段可能不同，不能仅凭其他客户端、旧教程或第三方转换器的写法判断当前核心一定接受。

### 5. 标签引用错误

配置中的路由、DNS、出站或其他对象可能通过标签互相引用。即使 JSON 语法正确，如果某个字段引用了不存在的标签，初始化阶段仍可能失败。排查时应同时检查标签的拼写、大小写和配置层级，不要只检查引用位置本身。

## 五、检查通过后还要做什么

`sing-box check` 成功返回，只能说明这次命令执行没有报告配置初始化错误；它不等于以下事项已经得到证明：

- 网络线路一定可达。
- 远端服务器一定在线。
- DNS 查询一定正常。
- TUN 一定成功接管系统流量。
- 所有应用的连接都会按照预期规则路由。
- 当前客户端的图形界面一定会完整支持该配置。

因此，检查成功后仍应使用与实际运行环境一致的方式启动，并观察运行日志、监听端口、系统代理或 TUN 状态，再用实际应用进行验证。检查失败时则先修复首个明确错误，再重新执行命令；一次修改多个互不相关的字段，会增加定位难度。

## 常见问题

### Q1：`sing-box check` 没有输出，是不是一定成功？

不能只凭输出是否为空下结论。应在命令执行后读取 `$?`、`$LASTEXITCODE` 或 `%ERRORLEVEL%`。同时确认你调用的确实是目标 sing-box 可执行文件，而不是客户端包装脚本或其他同名程序。

### Q2：返回码为 1，能否直接判断是哪一个字段错了？

不能。返回码主要用于判断命令是否成功结束，具体原因仍应以完整错误输出为准。返回码本身不是字段错误码表，不能把 `1` 解释成某个固定字段、某种协议或某一个版本问题。

### Q3：JSON 校验通过，为什么 `sing-box check` 仍然失败？

JSON 校验只说明文本符合 JSON 语法。`sing-box check` 还会读取配置并尝试初始化相关对象，因此可能继续发现字段类型、必填项、标签引用或组件参数问题。应按照 sing-box 输出的具体上下文逐项处理。

### Q4：`sing-box check` 通过后，启动仍然失败，说明检查命令没用吗？

不代表命令无效。检查命令主要覆盖配置读取和初始化阶段；真正运行时还可能受到权限、端口占用、系统网络、文件权限、TUN 能力、远端连接和客户端封装方式影响。检查通过后仍需要进行运行时验证。

### Q5：可以直接对订阅链接执行 `sing-box check` 吗？

本文命令针对本地配置文件路径，例如 `-c config.json`。订阅链接通常需要先由客户端或转换工具获取并生成 sing-box 能读取的本地配置，再检查生成文件。不要把带有身份信息的订阅链接粘贴到公共脚本、日志或问题反馈中。

### Q6：不同版本的 sing-box 都能使用同样的检查命令吗？

命令形式应以当前安装版本的官方文档和命令帮助为准。本文没有指定某个版本号，也不根据记忆判断未在本次资料中核实的版本差异。若客户端内置核心版本未知，先在该客户端或命令行中确认实际核心，再按对应文档检查配置。

## 参考资料

- https://sing-box.sagernet.org/configuration/
- https://sing-box.sagernet.org/changelog/
- https://github.com/SagerNet/sing-box/blob/testing/cmd/sing-box/cmd_check.go
- https://github.com/SagerNet/sing-box/blob/testing/cmd/sing-box/main.go
- https://go.dev/src/log/log.go

## 关于 边界云加速

边界云加速提供跨平台网络连接与订阅使用服务，适用于需要在 Windows、macOS、Android 和 iOS 上配置客户端的用户。更多服务说明与使用入口请访问官网：[https://www.bianjiehub.com/](https://www.bianjiehub.com/)。