> 本文由 [边界云加速](https://www.bianjiehub.com/) 整理，更新于 2026-12-24。

# sing-box check 配置检查怎么判断成功？用返回码排查配置错误

**一句话结论：**执行 `sing-box check` 后，不要只看终端有没有输出，应紧接着读取命令返回码；在常见 shell 中，成功分支对应返回码 `0`，非成功分支对应非 `0`。不过，检查命令成功只代表配置检查过程正常结束，不等于远程节点、网络链路或实际代理连接一定正常。

## 适用场景

本文只处理一个命令：`sing-box check`，不展开 DNS、TUN、路由规则或节点测速。它适合用于以下情况：

- 修改 JSON 配置后，在启动前做一次基础检查；
- 排查客户端提示“配置错误”或启动失败的问题；
- 在脚本、CI 或服务启动流程中设置配置检查门槛；
- 需要同时保存错误输出和返回码，方便复现问题。

官方配置文档将 `sing-box check` 列为配置相关命令。官方 `cmd_check.go` 显示，该子命令会读取并合并配置，然后调用实例创建逻辑；创建失败时返回错误，成功创建后关闭实例。程序入口继续执行命令并通过错误处理函数处理失败。因此，本文建议使用系统实际返回码判断命令分支，而不是匹配某一条日志文字。([sing-box.sagernet.org](https://sing-box.sagernet.org/configuration/))

如果配置来自边界云加速的订阅转换结果，请先确认本地保存的文件就是客户端实际使用的那一份，再执行检查。不要只检查一个同名的旧文件，否则即使检查成功，也不能说明客户端加载的配置没有问题。

## 分步骤操作

### 第一步：确认配置文件路径

将要检查的文件放在一个确定位置。为了避免路径混淆，下面统一使用当前目录中的 `config.json`：

```text
config.json
```

配置文件应当是有效的 JSON，并且内容符合当前使用的 sing-box 构建版本。官方文档说明 sing-box 使用 JSON 配置文件，但不同版本支持的配置字段可能存在差异；本文不指定版本号，也不把某个版本的字段列表当作所有版本都适用。([sing-box.sagernet.org](https://sing-box.sagernet.org/configuration/))

如果文件不在当前目录，请先切换到文件所在目录，或者在命令中使用你已经确认存在的路径。排查时建议记录文件的绝对路径、修改时间和文件大小，避免命令检查的文件与图形客户端读取的文件不一致。

### 第二步：执行配置检查

在 Linux 或 macOS 终端中运行：

```bash
sing-box check -c config.json
```

官方文档列出了 `sing-box check` 命令；官方项目问题记录中也使用了 `sing-box check -c config.json` 的实际调用形式。若当前构建显示的帮助信息与此不同，应以本机二进制的帮助信息为准，不要强行套用其他版本的参数。([sing-box.sagernet.org](https://sing-box.sagernet.org/configuration/))

Windows PowerShell 中可以使用同样的命令格式：

```powershell
sing-box.exe check -c .\config.json
```

命令执行后，先不要运行其他命令，再读取返回状态。因为 `$?`、`$LASTEXITCODE` 或 `$?` 的含义与 shell 环境有关，必须使用对应系统的写法。

### 第三步：在 Linux 和 macOS 中读取返回码

在类 Unix shell 中，使用 `$?` 保存刚刚执行的命令状态：

```bash
sing-box check -c config.json
status=$?
printf 'sing-box check exit status: %s\n' "$status"
```

`status` 为 `0` 时，shell 会把这次命令视为成功；`status` 为非 `0` 时，表示命令以失败状态结束。这里的 `0` 是系统命令成功状态的判断方式，不应继续推断某个具体的非零数字就是“JSON 错误”“节点错误”或其他固定错误类型。官方 `check` 子命令返回的是错误对象，程序入口负责处理该错误；本文检索到的官方资料没有为每一种检查失败定义一个统一业务错误码。([github.com](https://github.com/SagerNet/sing-box/blob/testing/cmd/sing-box/cmd_check.go))

也可以直接使用条件判断：

```bash
if sing-box check -c config.json; then
  printf '%s\n' 'configuration check passed'
else
  printf '%s\n' 'configuration check failed'
fi
```

这种写法适合放进启动脚本。它只判断命令是否进入成功分支，不依赖某一行日志是否出现，也不会把非零返回码误读成某个固定错误编号。

### 第四步：在 Windows PowerShell 中读取返回码

PowerShell 可以使用 `$LASTEXITCODE` 读取外部程序最近一次执行的退出状态：

```powershell
sing-box.exe check -c .\config.json
$status = $LASTEXITCODE
Write-Output "sing-box check exit status: $status"
```

也可以根据状态停止后续操作：

```powershell
sing-box.exe check -c .\config.json
if ($LASTEXITCODE -eq 0) {
    Write-Output 'configuration check passed'
} else {
    Write-Output 'configuration check failed'
    exit $LASTEXITCODE
}
```

如果脚本后面还会启动 sing-box，建议在失败分支立即停止。这样可以避免配置检查已经失败，但脚本仍然继续启动服务，导致真正的错误日志被后续输出淹没。

### 第五步：用一个可控错误验证脚本逻辑

为了确认脚本确实读取了返回码，可以复制一份配置文件，并在副本中删除最后一个右花括号 `}`，保存为 `invalid-config.json`。然后运行：

```bash
sing-box check -c invalid-config.json
status=$?
printf 'sing-box check exit status: %s\n' "$status"
```

测试时应记录两项信息：一是终端输出的错误内容，二是 `status` 的实际数值。不同构建版本的错误文字、日志格式和调用栈可能变化，因此自动化脚本不应依赖完整日志文本；更稳妥的做法是保存原始输出，并根据返回状态决定是否继续。

测试完成后删除 `invalid-config.json`，或者将其移出客户端配置目录，避免图形客户端误加载这个故意损坏的文件。

### 第六步：正确理解检查通过的范围

`check` 通过后，可以说明这次命令完成了配置读取及其对应的实例创建检查。根据官方源码，检查逻辑在实例创建成功后会关闭实例，因此它不是持续运行服务的命令。([github.com](https://github.com/SagerNet/sing-box/blob/testing/cmd/sing-box/cmd_check.go))

这仍然不能证明以下事项一定正常：

- 远程服务器可以连接；
- 域名解析、TLS 握手或网络路由没有问题；
- TUN、端口、系统权限等运行环境满足要求；
- 图形客户端加载的就是刚刚检查的文件；
- 订阅中的所有节点都可以实际使用。

官方项目中也能看到 `check` 因权限或配置初始化路径出现异常的实际问题记录。因此，出现崩溃、权限错误或与特定入站类型相关的异常时，应记录系统、构建版本、完整配置和完整输出，再按当前版本的官方资料继续排查。([github.com](https://github.com/SagerNet/sing-box/issues/2544))

## 常见问题

### 1. 终端没有输出，能否直接认为检查成功？

不能。日志可能为空、被重定向，或被图形客户端隐藏。应使用 `$?`、`$LASTEXITCODE` 或条件判断读取返回状态。只有在对应环境的成功分支中，才能把这次命令记录为成功结束。

### 2. 为什么返回码为 0，但实际连接仍然失败？

因为配置检查和实际连接是两个阶段。检查命令主要处理配置读取与初始化检查，不能替代远程连接、DNS、TLS、权限、端口占用或客户端接管状态测试。返回码为 `0` 应表述为“检查命令正常结束”，不要表述为“代理已经连接成功”。

### 3. 失败时应该记住哪个错误码？

不要预先假定某个非零数字对应某一种错误。应同时保存实际返回码、完整标准错误输出、配置文件路径、操作系统和当前使用的 sing-box 版本。本文检索到的官方 `check` 源码展示了错误返回路径，但没有为全部配置错误定义一个可通用套用的错误码表。([github.com](https://github.com/SagerNet/sing-box/blob/testing/cmd/sing-box/cmd_check.go))

### 4. 为什么命令检查通过，客户端仍提示配置错误？

最常见的原因之一是检查了错误的文件。命令使用的是你在参数中指定的路径，而图形客户端可能使用自己的配置目录、生成文件或工作目录。应核对绝对路径、文件修改时间和内容摘要，确认两者确实是同一份配置。

### 5. 可以把 `check` 放进自动启动脚本吗？

可以。推荐把它作为启动前的失败门槛：先执行检查，成功后再继续启动；失败时保存输出并停止后续流程。不要用 `grep` 匹配某一条日志作为唯一判断条件，也不要在检查失败后无条件执行启动命令。

### 6. 是否可以把返回码非零直接解释成“配置格式错误”？

不可以。配置读取失败、实例创建失败、权限问题或其他初始化异常都可能导致命令未成功结束。准确原因应以完整错误输出和当前版本的官方文档、源码为准，不能仅凭返回码数字推断具体故障。

## 参考资料

1. https://sing-box.sagernet.org/configuration/
2. https://github.com/SagerNet/sing-box/blob/testing/cmd/sing-box/cmd_check.go
3. https://github.com/SagerNet/sing-box/blob/testing/cmd/sing-box/main.go
4. https://github.com/SagerNet/sing-box/issues/2544

## 关于 边界云加速

该平台整理跨平台客户端、订阅导入与网络故障排查教程，帮助用户按步骤核对配置和运行环境。更多使用说明请访问官网：https://www.bianjiehub.com/