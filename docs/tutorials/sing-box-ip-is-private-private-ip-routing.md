> 本文由 [边界云加速](https://www.bianjiehub.com/) 整理，更新于 2026-12-23。

# sing-box ip_is_private 怎么配置？私有 IP 直连规则与排查

一句话结论：`ip_is_private` 是 sing-box 路由规则中的目标 IP 匹配字段，官方文档将其描述为匹配 non-public IP；使用时应把它理解为 sing-box 当前实现的私有 IP 判断条件，不要自行扩大为“所有不能从公网访问的地址”或“所有特殊保留地址”。如需精确控制某个网段，应使用 `ip_cidr`。([sing-box.sagernet.org](https://sing-box.sagernet.org/configuration/route/rule/))

## 适用场景

这个字段通常适合以下场景：

- TUN 接管流量后，希望符合该匹配条件的内网目标交给 `direct` 出站；
- 访问路由器、NAS、打印机或其他局域网服务时，避免将目标交给代理出站；
- 已经有一个直连出站，希望用一条路由规则处理常见私有地址；
- 需要区分“通用私有地址直连”和“指定企业网段通过某个网络接口”两类流量。

需要特别注意，`ip_is_private` 只参与 sing-box 的路由匹配。它不会自动创建操作系统路由，不会改变网卡状态，也不会修复目标设备的防火墙、无线隔离或企业 VPN 配置。官方 TUN 示例也是把它放在路由规则中，并将命中的连接交给 `direct`，这说明它解决的是“选择哪个出站”的问题，而不是完整的局域网连通性问题。([github.com](https://github.com/SagerNet/sing-box.sagernet.org/blob/main/content/docs/manual/proxy/client.mdx))

## 1. 先准备一个直连出站

`route.rules` 中的 `outbound` 应填写已经存在的出站标签。下面是一个最小示例：

```json
{
  "outbounds": [
    {
      "type": "direct",
      "tag": "direct"
    }
  ]
}
```

如果现有配置中的直连出站标签不是 `direct`，后续规则必须使用实际标签。`outbound` 不是出站类型字段，不能写成 `"outbound": "direct"` 后再期待 sing-box 自动创建出站；它引用的是 `outbounds` 中的 `tag`。

## 2. 添加 ip_is_private 路由规则

在 `route.rules` 中加入下面的规则：

```json
{
  "route": {
    "rules": [
      {
        "ip_is_private": true,
        "outbound": "direct"
      }
    ],
    "final": "proxy"
  }
}
```

这段配置的含义是：目标 IP 满足 `ip_is_private: true` 的匹配条件时，使用标签为 `direct` 的出站；没有命中该规则的流量继续交给 `final` 指定的出站。示例中的 `proxy` 只是标签占位，必须改成配置中真实存在的出站标签，不能直接复制后不检查。

sing-box 官方路由文档将该字段列为默认路由规则字段，并说明其作用是匹配 non-public IP；文档没有把它定义为“所有非公网地址”的通用分类器。因此，遇到回环、链路本地、组播、未指定地址或其他特殊地址时，不应只根据“它不能正常访问公网”这一点推断一定会命中该规则。([sing-box.sagernet.org](https://sing-box.sagernet.org/configuration/route/rule/))

## 3. 需要精确范围时，优先使用 ip_cidr

如果你的目标是某个明确网段，例如公司内网使用 `172.20.0.0/16`，可以直接写 `ip_cidr`：

```json
{
  "route": {
    "rules": [
      {
        "ip_cidr": [
          "172.20.0.0/16"
        ],
        "outbound": "corporate-direct"
      },
      {
        "ip_is_private": true,
        "outbound": "direct"
      }
    ],
    "final": "proxy"
  }
}
```

这里要求 `outbounds` 中已经存在 `corporate-direct` 标签。第一条规则用于处理需要特殊网络接口或特殊出站的企业网段，第二条规则再处理其余符合 `ip_is_private` 条件的目标。这样写的好处是范围清晰，也不会把某个需要经过企业 VPN 的网段过早交给普通直连。

规则顺序很重要。官方路由规则使用多个匹配字段组合规则，实际配置中如果同一个目标同时符合多条规则，前面更具体的处理应放在通用规则之前。sing-box 社区的企业 VPN 示例也采用了“指定 `ip_cidr` 在前、`ip_is_private` 在后”的写法；该示例只能说明规则设计思路，不能替代你自己的网段和出站标签。([github.com](https://github.com/SagerNet/sing-box/issues/3586))

## 4. TUN 场景下区分“路由匹配”和“系统转发”

在 TUN 模式中，数据包通常先进入虚拟网卡，再由 sing-box 解析连接并交给路由器。官方客户端说明中的流程包括 TUN、sing-tun 协议栈、路由器、`direct` 或代理出站，最后才到达系统默认网络接口或代理服务器。因此，`ip_is_private` 命中后选择 `direct`，并不代表系统一定存在到目标网段的可用路径。([github.com](https://github.com/SagerNet/sing-box.sagernet.org/blob/main/content/docs/manual/proxy/client.mdx))

排查时建议把问题拆成三层：

1. **规则层**：目标 IP 是否满足 `ip_is_private`，以及规则是否排在会提前处理该连接的规则之后或之前；
2. **出站层**：命中后引用的标签是否存在，直连出站是否绑定了正确的接口；
3. **系统层**：操作系统是否有到目标网段的路由，目标设备是否允许当前客户端访问。

不要因为目标地址属于内网，就直接把所有 TUN 地址、虚拟网卡地址或企业 VPN 地址都写入同一条规则。若某个网段需要明确控制，请用实际地址和 `ip_cidr` 表达；若无法确认某个特殊地址是否属于 sing-box 的匹配集合，应以当前版本的官方文档和实际日志为准，而不是根据地址用途猜测。

## 5. 检查配置文件并进行最小化验证

修改后可以先检查配置文件是否能够被解析：

```bash
sing-box check -c config.json
```

检查通过只能说明配置文件通过了该命令的检查，不能证明目标网段可达、网卡名称正确、TUN 不存在回环，也不能证明每条运行时规则都会按预期处理。验证连通性时，应使用一个明确的目标地址，并同时观察 sing-box 日志与操作系统路由表。

例如将边界云加速的订阅配置导入 sing-box 后，如果要验证局域网访问，应先确认实际运行的配置文件中是否保留了这条规则，再进行下面的测试：

1. 使用目标 IP 直接访问局域网服务，先排除域名解析因素；
2. 确认目标 IP 是否命中 `ip_is_private`，以及最终出站标签是否为 `direct`；
3. 再测试一个明确的公网目标，确认它没有被这条规则错误地处理；
4. 如果存在企业 VPN，单独测试企业网段，并检查它是否被前面的 `ip_cidr` 规则接管；
5. 若直连仍失败，检查系统路由、接口绑定、无线客户端隔离和目标主机防火墙。

如果使用域名访问内网服务，还要确认域名最终解析出的地址。`ip_is_private` 是 IP 匹配字段，不是域名分类字段；同一个域名解析到私有地址和公网地址时，连接阶段可能表现不同。DNS 服务器选择、DNS 规则和路由规则属于不同处理阶段，不应把 DNS 问题直接归因于该字段。

## 常见问题

### 1. `ip_is_private: true` 是否等于匹配所有非公网地址？

不应这样理解。官方文档使用的是“Match non-public IP”这一描述，但没有在该字段说明中承诺所有特殊、保留、回环、链路本地、组播或未指定地址都会统一命中。本文将它限定为 sing-box 当前实现的匹配条件；需要确定范围时，应查阅正在使用版本的官方文档，或对具体目标进行日志验证。([sing-box.sagernet.org](https://sing-box.sagernet.org/configuration/route/rule/))

### 2. 什么时候应该使用 `ip_cidr`？

当你只想匹配一个或多个确定网段时，优先使用 `ip_cidr`。例如企业 VPN 只负责 `172.20.0.0/16`，就把这个 CIDR 放在更通用的 `ip_is_private` 规则之前。这样可以避免把所有符合私有 IP 条件的目标都交给同一个出站。

### 3. 规则写好了，路由器管理页仍然打不开，怎么办？

先用目标 IP 测试，再查看最终出站和系统路由。如果日志显示已经走 `direct`，问题就不一定在 `ip_is_private`，还可能是操作系统没有到该网段的路由、当前 Wi-Fi 开启了客户端隔离、目标设备拒绝访问，或者直连出站选择了错误的接口。该字段只负责路由匹配，不能代替这些网络条件。

### 4. 为什么公网地址没有走代理？

检查 `route.final`、前置规则和出站标签。`ip_is_private` 只是一条规则，如果前面存在更宽泛的规则，或者 `final` 本身就是直连，公网流量仍可能不经过代理。还要确认实际运行的配置文件与手工修改的是同一个文件，图形客户端生成订阅配置时也可能覆盖本地改动。

### 5. `ip_is_private` 可以放在 DNS 规则里吗？

不能把它当作 DNS 规则字段使用。它属于路由规则，用于匹配连接的目标 IP。DNS 查询由 DNS 配置和 DNS 规则处理，域名解析结果再影响后续连接的目标地址。排查时应分别确认 DNS 服务器、解析结果和路由出站，不要仅凭域名访问失败判断该字段无效。

### 6. 使用 TUN 后出现回环或异常流量，是否一定是这个字段错误？

不能直接下结论。官方仓库中有 Windows TUN 与 `direct` 出站回到同一 TUN 的问题讨论，说明这类现象还与 TUN 对端地址、自动路由、系统 DNS 和操作系统网络栈有关。应先确认日志中的目标地址、入站、出站和系统路由，再决定是否需要针对实际 TUN 地址增加更具体的处理。不要把未经确认的示例网段复制到所有设备。([github.com](https://github.com/SagerNet/sing-box/issues/4455))

## 参考资料

1. [sing-box Route Rule 官方文档](https://sing-box.sagernet.org/configuration/route/rule/)
2. [sing-box 官方仓库：Route Rule 文档](https://github.com/SagerNet/sing-box/blob/testing/docs/configuration/route/rule.md)
3. [sing-box 官方客户端与 TUN 使用说明](https://github.com/SagerNet/sing-box.sagernet.org/blob/main/content/docs/manual/proxy/client.mdx)
4. [sing-box route/rule API 文档：IPIsPrivateItem](https://pkg.go.dev/github.com/sagernet/sing-box/route/rule)
5. [sing-box TUN 中 ip_is_private 路由讨论](https://github.com/SagerNet/sing-box/issues/2858)
6. [sing-box Windows TUN direct 出站回环问题](https://github.com/SagerNet/sing-box/issues/4455)

## 关于 边界云加速

边界云加速提供跨平台网络加速与订阅使用服务，本文仅介绍 sing-box 路由字段的配置与排查思路。使用网络服务时请遵守当地法律法规，官网地址：[https://www.bianjiehub.com/](https://www.bianjiehub.com/)。