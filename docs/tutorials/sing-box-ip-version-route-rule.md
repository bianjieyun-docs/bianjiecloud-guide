> 本文由 [边界云加速](https://www.bianjiehub.com/) 整理，更新于 2026-12-30。

# sing-box ip_version 怎么配置？按 IPv4 / IPv6 分流排查教程

## 一句话结论

在 sing-box 的 `route.rules` 中，使用 `"ip_version": 4` 匹配 IPv4 目标地址，使用 `"ip_version": 6` 匹配 IPv6 目标地址；如果不填写这个字段，则不限制 IP 版本。官方路由规则文档明确规定该字段只接受 `4` 或 `6`，并说明字段为空时不进行版本限制。([sing-box.sagernet.org](https://sing-box.sagernet.org/configuration/route/rule/))

## 适用场景

本文只讨论 sing-box 路由规则中的 `ip_version` 字段，适合以下情况：

- 希望让 IPv4 连接和 IPv6 连接使用不同的出站；
- IPv6 网络可用，但某些连接仍然走到了默认出站；
- 使用域名访问时，怀疑解析结果和预期的 IP 版本不同；
- 配置能够启动，但日志中没有出现预期的 IPv4 或 IPv6 匹配记录；
- 在 Windows、macOS、Linux 或支持 sing-box 内核的图形客户端中排查双栈网络问题。

需要注意，`ip_version` 是匹配条件，不是“强制把域名解析成 IPv4 或 IPv6”的开关。它用于判断当前连接目标属于哪一种 IP 地址族。官方源码中的路由元数据包含目标地址，官方 Issue 中也展示了连接解析出 IPv4 地址后命中 `ip_version=4` 规则的调试日志。([github.com](https://github.com/SagerNet/sing-box/blob/testing/adapter/router.go))

## 分步骤配置

### 第一步：确认出站标签已经存在

路由规则需要把命中的连接交给一个已存在的出站。下面是一个可直接用于本地验证的最小配置：监听本机 `127.0.0.1:2080`，IPv4 连接交给 `block`，IPv6 连接交给 `direct`，其他连接也交给 `direct`。

```json
{
  "log": {
    "level": "debug"
  },
  "inbounds": [
    {
      "type": "mixed",
      "tag": "mixed-in",
      "listen": "127.0.0.1",
      "listen_port": 2080
    }
  ],
  "outbounds": [
    {
      "type": "direct",
      "tag": "direct"
    },
    {
      "type": "block",
      "tag": "block"
    }
  ],
  "route": {
    "rules": [
      {
        "ip_version": 4,
        "action": "route",
        "outbound": "block"
      },
      {
        "ip_version": 6,
        "action": "route",
        "outbound": "direct"
      }
    ],
    "final": "direct"
  }
}
```

这个示例的目的不是提供实际代理策略，而是用两个明显不同的处理结果验证匹配：IPv4 连接会被阻断，IPv6 连接会尝试直连，未匹配的连接由默认出站处理。验证完成后，可以把 `block` 替换为你配置中实际存在的出站标签。

### 第二步：理解两个取值的含义

```json
{
  "ip_version": 4,
  "action": "route",
  "outbound": "block"
}
```

这条规则只匹配 IPv4 目标地址。

```json
{
  "ip_version": 6,
  "action": "route",
  "outbound": "direct"
}
```

这条规则只匹配 IPv6 目标地址。

官方文档没有为 `ip_version` 提供其他整数含义，也没有把空值解释成“优先 IPv4”或“优先 IPv6”。因此不要写成 `"ip_version": "4"`，也不要使用 `"ip_version": 0`、`"ip_version": "ipv4"` 等未被文档定义的形式。([sing-box.sagernet.org](https://sing-box.sagernet.org/configuration/route/rule/))

### 第三步：检查规则排列顺序

如果同一连接还可能命中其他规则，应先确认 `ip_version` 规则是否位于预期位置。排查时可以暂时把规则简化为只有 IPv4、IPv6 两条，再观察结果；不要一开始同时加入大量条件，否则很难判断到底是 IP 版本没有匹配，还是前面的规则已经处理了连接。

下面是一个适合观察日志的简化结构：

```json
{
  "route": {
    "rules": [
      {
        "ip_version": 4,
        "action": "route",
        "outbound": "direct"
      },
      {
        "ip_version": 6,
        "action": "route",
        "outbound": "direct"
      }
    ],
    "final": "direct"
  }
}
```

这里两个分支都使用 `direct`，重点是观察命中的 IP 版本，而不是比较出站效果。确认日志正常后，再替换为实际使用的出站。

### 第四步：用真实连接触发规则

仅执行配置检查不能证明某条路由规则一定会被命中。应启动配置，再通过本地 mixed 端口发起请求。例如：

```bash
curl --proxy http://127.0.0.1:2080/ --connect-timeout 5 https://example.com/
```

如果测试环境支持 IPv4 和 IPv6，可以分别访问已知的 IPv4 或 IPv6 地址进行对照。使用 IPv6 字面量时，URL 中的地址需要放在方括号内，例如：

```bash
curl --proxy http://127.0.0.1:2080/ --connect-timeout 5 "https://[2606:4700:4700::1111]/"
```

上述地址能否连通取决于本地网络、目标服务和证书校验，命令失败本身不能直接证明 `ip_version` 配置错误。更可靠的判断方式是同时查看 sing-box 的 debug 日志，确认实际目标地址以及是否出现对应的 IPv4 或 IPv6 匹配记录。

### 第五步：查看调试日志中的实际地址族

把日志级别设置为 `debug` 后，重新发起请求。官方 Issue 中曾记录过类似的调试信息：域名解析得到 IPv4 地址后，路由日志显示 `match[0] ip_version=4`，随后连接交给指定出站。这个案例可以作为日志形态参考，但不能把其中的出站名称或网络环境直接照搬到其他配置。([github.com](https://github.com/SagerNet/sing-box/issues/720))

建议按下面顺序判断：

1. 日志是否显示请求已经进入 sing-box；
2. 目标地址最终是 IPv4 还是 IPv6；
3. 是否出现与目标地址族对应的 `ip_version` 匹配信息；
4. 命中后是否交给了预期的出站；
5. 如果没有命中，是否由默认出站继续处理。

源码层面，sing-box 的路由器会初始化配置中的规则，并在路由流程中使用连接元数据进行判断；这说明配置解析成功和实际连接命中是两个不同阶段。仅看到程序启动，不足以证明 `ip_version` 分流已经生效。([github.com](https://github.com/SagerNet/sing-box/blob/testing/adapter/router.go))

## 常见问题

### 1. 为什么写了 `ip_version: 6`，但规则没有命中？

先确认目标连接确实使用了 IPv6 地址。域名可能同时返回 A 和 AAAA 记录，实际连接使用哪一种地址取决于解析结果、网络可达性和客户端行为。请查看 debug 日志中的最终目标地址，不要只根据域名是否支持 IPv6 来判断。

另外，官方 Issue 中存在域名解析后未按预期命中的案例，说明“域名有 IPv6 记录”和“当前连接已经使用 IPv6”不是同一个概念。排查时应以实际连接日志为准。([github.com](https://github.com/SagerNet/sing-box/issues/720))

### 2. `ip_version` 可以写成 `ipv4` 或 `ipv6` 吗？

不建议这样写。官方路由规则文档定义的取值是数字 `4` 或 `6`，因此应使用：

```json
"ip_version": 4
```

或：

```json
"ip_version": 6
```

字符串形式属于未按官方字段定义书写的配置，是否被特定客户端额外转换需要核实，不能当作 sing-box 通用写法。([sing-box.sagernet.org](https://sing-box.sagernet.org/configuration/route/rule/))

### 3. 不写 `ip_version` 是不是默认 IPv4？

不是。官方文档说明该字段为空时不限制 IP 版本，也就是规则不会因为 IPv4 或 IPv6 而排除连接。若你希望明确区分两种地址族，就分别写 `4` 和 `6`；不要把省略字段理解成“优先 IPv4”。([sing-box.sagernet.org](https://sing-box.sagernet.org/configuration/route/rule/))

### 4. 配置能启动，但 IPv4 和 IPv6 仍然走同一个出站，正常吗？

可能正常。首先检查两条规则是否本来就指向同一个出站；其次确认测试请求的实际目标地址；最后确认是否存在更早处理连接的规则。建议使用前文的最小配置和 debug 日志先完成匹配验证，再逐步恢复其他路由设置。

如果你通过边界云加速导入的是完整订阅配置，建议先复制配置进行本地排查，不要直接修改线上订阅内容；订阅更新可能覆盖手工改动。

### 5. `ip_version` 能不能控制 DNS 查询本身？

本文不讨论 DNS 规则或 DNS 查询策略。这里的 `ip_version` 只作为路由规则字段说明，排查时请区分“域名解析得到什么地址”和“连接最终使用什么地址”这两个阶段。不要仅凭 DNS 查询结果推断路由规则已经命中。

## 参考资料

- https://sing-box.sagernet.org/configuration/route/rule/
- https://github.com/SagerNet/sing-box/blob/testing/docs/configuration/route/rule.md
- https://github.com/SagerNet/sing-box/blob/testing/adapter/router.go
- https://github.com/SagerNet/sing-box/blob/testing/route/router.go
- https://github.com/SagerNet/sing-box/issues/720

## 关于 边界云加速

边界云加速提供跨平台网络连接与订阅使用相关的教程，覆盖 Windows、macOS、Android、iOS 以及常见代理客户端。更多平台说明和使用文档请访问官网：https://www.bianjiehub.com/ 。