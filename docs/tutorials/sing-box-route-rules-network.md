> 本文由 [边界云加速](https://www.bianjiehub.com/) 整理，更新于 2026-12-05。

# sing-box route.rules[*].network 怎么配置？按 TCP、UDP 与 ICMP 分流排查

**一句话结论：** `route.rules[*].network` 用来匹配连接的网络类型，当前可写 `tcp`、`udp` 或 `icmp`；如果规则只希望处理某一种传输类型，应把它放在对应的 `route.rules` 条目中，并确认流量入口、客户端平台和出站类型都支持该网络类型。sing-box 官方文档将 `network` 定义为路由规则匹配字段，源码也会把 TCP、UDP 和 ICMP 流量转换为对应的内部网络名称后再参与规则判断。([github.com](https://github.com/SagerNet/sing-box/blob/testing/docs/configuration/route/rule.md))

## 适用场景

这个字段适合以下情况：

- 只想让 TCP 连接走代理，而不改变 UDP 连接的处理方式；
- 需要把 TCP 和 UDP 分别交给不同的出站；
- 使用 TUN、WireGuard 或 Tailscale 接收流量时，希望单独识别 ICMP，例如排查 ping 请求的路由；
- 规则中已经有域名、IP 或进程条件，但由于 TCP 与 UDP 的行为不同，仍然无法准确命中；
- 访问网页正常，但基于 UDP 的应用、DNS、QUIC 或实时通信连接表现异常，需要先确认规则是否匹配到了正确的网络类型。

`network` 匹配的是传输层网络类型，不是应用协议名称。例如，HTTPS 通常建立在 TCP 上，但 HTTP/3 使用 QUIC 时通常基于 UDP；因此不能把 `https`、`quic` 或 `dns` 直接写入 `network`。如果需要匹配应用协议，应使用其他规则字段或协议识别机制，而不是把应用名称当作 `network` 的值。官方文档列出的值只有 `tcp`、`udp` 和 `icmp`。([github.com](https://github.com/SagerNet/sing-box/blob/testing/docs/configuration/route/rule.md))

## 字段语法

在普通路由规则中，字段位于 `route.rules` 数组的单个规则对象内：

```json
{
  "route": {
    "rules": [
      {
        "network": ["tcp"],
        "action": "route",
        "outbound": "proxy"
      }
    ]
  }
}
```

`network` 可以写成包含一个值的数组，也可以按 sing-box 配置结构中的单值数组习惯只放一个元素。常用值如下：

| 值 | 匹配对象 | 典型用途 |
| --- | --- | --- |
| `tcp` | TCP 连接 | 网页、HTTPS、SSH 等基于 TCP 的连接 |
| `udp` | UDP 连接 | DNS、QUIC、部分实时通信和游戏流量 |
| `icmp` | ICMP echo 等 ICMP 流量 | TUN、WireGuard、Tailscale 场景下的 ping 排查 |

其中，`icmp` 并不是所有入口和出站组合都能使用。官方说明中，ICMP 流量来自 TUN、WireGuard 或 Tailscale 入站时，才可在相应的预匹配流程中参与路由；可承载这类流量的目标包括 Direct、WireGuard 和 Tailscale 出站。([github.com](https://github.com/SagerNet/sing-box/blob/testing/docs/configuration/route/rule.md))

## 分步骤配置

### 第一步：确认出站标签

`network` 只负责匹配类型，真正决定流量去向的仍然是规则动作和目标出站。因此，配置前应先确认目标出站的 `tag`，并保证规则中引用的标签完全一致。下面示例使用一个本地 SOCKS 入站、一个 `direct` 出站和一个名为 `proxy` 的代理出站；其中代理出站的具体协议参数需要替换为你实际使用的节点配置，不能随意填写不存在的服务器信息。

如果只是验证字段匹配逻辑，可以先使用 `direct` 出站完成本地测试：

```json
{
  "log": {
    "level": "info"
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
        "network": ["udp"],
        "action": "route",
        "outbound": "block"
      },
      {
        "network": ["tcp"],
        "action": "route",
        "outbound": "direct"
      }
    ],
    "final": "direct"
  }
}
```

这个示例的含义是：UDP 流量被送往 `block`，TCP 流量被送往 `direct`，未匹配到上述类型的流量使用 `final` 指定的默认出站。将 UDP 指向 `block` 只是为了观察规则是否命中，实际使用时应根据需求改成可用的出站。`action: route` 需要通过 `outbound` 指定目标标签，目标标签必须存在于 `outbounds` 中。([sing-box.sagernet.org](https://sing-box.sagernet.org/configuration/route/rule_action/))

### 第二步：按网络类型拆分规则

如果 TCP 和 UDP 需要不同处理方式，建议拆成两个独立规则，而不是把二者混在一个规则里。例如：

```json
{
  "route": {
    "rules": [
      {
        "network": ["tcp"],
        "action": "route",
        "outbound": "proxy"
      },
      {
        "network": ["udp"],
        "action": "route",
        "outbound": "direct"
      }
    ],
    "final": "proxy"
  }
}
```

这样写的好处是排查范围清晰：TCP 连接只检查第一条规则，UDP 连接只检查第二条规则。如果把 `tcp` 和 `udp` 放在同一个数组中，该规则表示匹配其中任意一种网络类型，而不是要求一条连接同时具备 TCP 和 UDP。规则数组中的不同匹配字段通常按规则定义进行组合；同一字段的多个值适合表达“任意一个值匹配”的场景。

### 第三步：确认规则顺序

路由规则应按从具体到通用的顺序排列。比如，先放只匹配 UDP 的规则，再放只匹配 TCP 的规则，最后再使用 `final` 处理剩余流量。若前面的规则已经匹配并执行了路由动作，后面的规则不会再成为这条连接的主要处理路径，因此把一条不加 `network` 限制的宽泛规则放在前面，可能导致后面的 TCP 或 UDP 规则看起来“不生效”。

可以先只保留一条测试规则，并通过日志观察实际连接类型；确认命中后，再逐步加入域名、IP 或其他条件。不要同时修改多个字段，否则无法判断问题究竟来自 `network` 匹配、规则顺序还是目标出站。

### 第四步：分别测试 TCP 与 UDP

TCP 测试可以使用本机已知的 TCP 服务或普通网页连接；UDP 测试则需要使用确实产生 UDP 流量的应用。仅打开网页不能证明 UDP 规则有效，因为网页访问大多首先表现为 TCP，部分客户端是否使用 QUIC 还会受到浏览器、目标站点和网络环境影响。

如果使用 TUN 入口测试 ICMP，应确认系统权限、TUN 工作状态以及目标出站是否具备 ICMP 转发能力。官方源码在处理 TUN 流量时，会把 TCP、UDP、ICMP 分别映射到内部网络名称；ICMP 流量还会清除端口信息，因此不能用端口条件来替代 `network: ["icmp"]`。([github.com](https://github.com/SagerNet/sing-box/blob/testing/adapter/router.go))

在边界云加速的订阅配置中，如果你需要把订阅转换为 sing-box 配置后再手工增加这类规则，建议先备份原配置，再确认客户端是否允许编辑生成后的 JSON；不同客户端可能会在更新订阅时覆盖本地修改。

## 常见问题

### 1. `network: ["https"]` 为什么不生效？

因为 `https` 不是 `network` 字段允许的值。该字段只识别 `tcp`、`udp` 和 `icmp`。HTTPS 通常应匹配 `tcp`，而基于 QUIC 的 HTTP/3 通常应匹配 `udp`。如果你需要根据应用协议、域名或 TLS 特征分流，应使用对应的协议识别或域名规则，不要把应用协议名称写入 `network`。([github.com](https://github.com/SagerNet/sing-box/blob/testing/docs/configuration/route/rule.md))

### 2. 把 `tcp` 和 `udp` 写在一起，是否表示同时匹配 TCP 与 UDP？

不是。`network` 的多个值用于表示可匹配的网络类型集合，通常意味着 TCP 或 UDP 任一类型满足即可。若希望 TCP 和 UDP 走不同出站，应拆成两条规则，每条只写一个值，并分别指定目标出站。

### 3. UDP 规则没有命中，但网页访问正常，是什么原因？

网页正常只能说明至少有一类网页连接可用，不能证明测试流量是 UDP。浏览器可能使用 TCP，也可能因为环境限制没有使用 QUIC；此外，应用可能通过系统代理、独立 VPN 或其他网络栈发送流量，未经过当前 sing-box 入站。排查时应先确认应用确实产生 UDP，再确认该流量经过 sing-box 的 TUN、混合入站或其他实际入口。

### 4. `icmp` 规则为什么在普通 mixed 入站中没有效果？

ICMP 通常不是普通 TCP/UDP 代理入站能够直接承载的连接类型。sing-box 官方文档明确将 ICMP 路由场景与 TUN、WireGuard、Tailscale 等三层流量入口联系起来；如果当前流量只通过 mixed 入站进入，通常不会因为添加 `network: ["icmp"]` 就自动产生 ICMP 转发。([github.com](https://github.com/SagerNet/sing-box/blob/testing/docs/configuration/route/rule.md))

### 5. 规则写对了，为什么仍然走了 `final`？

重点检查三项：第一，实际连接类型是否与规则值一致；第二，规则是否位于更宽泛规则之后；第三，目标出站标签是否存在且能被当前客户端加载。如果使用的是图形客户端，还要确认订阅更新没有覆盖手工修改的配置。可以先用只包含一条 `network` 规则的最小配置进行验证，再逐步恢复其他规则。

### 6. `network` 能否和域名、端口一起使用？

可以在同一个普通规则中同时设置多个匹配条件，但这会缩小匹配范围。例如同时设置 `network: ["tcp"]` 和某个端口条件时，只有 TCP 且端口符合的连接才会匹配。排查阶段建议先单独验证 `network`，确认网络类型判断正确后，再增加其他条件，避免把多个问题混在一起。

## 参考资料

- https://sing-box.sagernet.org/configuration/route/rule/
- https://sing-box.sagernet.org/configuration/route/rule_action/
- https://github.com/SagerNet/sing-box/blob/testing/docs/configuration/route/rule.md
- https://github.com/SagerNet/sing-box/blob/testing/docs/schema.json
- https://github.com/SagerNet/sing-box/blob/testing/adapter/router.go
- https://github.com/SagerNet/sing-box/blob/testing/route/rule/rule_abstract.go
- https://github.com/SagerNet/sing-box/blob/testing/protocol/bridge/outbound.go

## 关于 边界云加速

边界云加速提供跨平台网络加速与订阅使用服务，支持在常见客户端中导入配置并按需进行分流排查。更多平台说明与使用帮助，请访问 [边界云加速官网](https://www.bianjiehub.com/)。