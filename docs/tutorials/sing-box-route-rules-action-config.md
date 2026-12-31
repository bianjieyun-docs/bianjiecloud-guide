> 本文由 [边界云加速](https://www.bianjiehub.com/) 整理，更新于 2026-11-29。

# sing-box route.rules[*].action 怎么配置？route、hijack-dns 与 reject 示例

**一句话结论：**`route.rules[*].action` 是 sing-box 路由规则匹配后的处理动作；最常用的是用 `"action": "route"` 将请求交给指定出站，DNS 请求可使用 `hijack-dns`，需要拒绝连接时使用 `reject`，而 `action` 本身是必填字段。([sing-box.sagernet.org](https://sing-box.sagernet.org/configuration/route/rule/))

## 适用场景

本文适合以下情况：

- 已经有一份 sing-box JSON 配置，但不清楚 `action` 应该写在哪里；
- 从旧配置迁移后，发现规则里的 `outbound` 写法与新文档不一致；
- 想让某些域名走代理、直连或拒绝，而不是修改全局 `route.final`；
- 想把 DNS 请求交给 sing-box DNS 模块处理；
- 配置导入客户端后没有报明显语法错误，但规则动作没有达到预期。

本文只讨论 `route.rules[*].action`，不展开 DNS 规则集、TUN 环路、测速或订阅格式等其他主题。

## 一、先理解 action 在规则中的位置

`action` 位于 `route.rules` 数组的每一条规则对象中。规则先根据域名、IP、端口、进程或其他匹配条件判断是否命中，命中后再执行对应动作。官方 Route Rule 文档将 `action` 标记为必填字段；旧式的同级 `outbound` 字段已在 sing-box 1.11.0 中标记为弃用，并迁移到 Rule Action 中。([sing-box.sagernet.org](https://sing-box.sagernet.org/configuration/route/rule/))

推荐使用下面这种结构：

```json
{
  "route": {
    "rules": [
      {
        "domain_suffix": ["example.com"],
        "action": "route",
        "outbound": "direct"
      }
    ],
    "final": "direct"
  }
}
```

这里有三个关键点：

1. `domain_suffix` 是匹配条件，表示按域名后缀匹配；
2. `action` 决定匹配后执行什么操作；
3. 当 `action` 为 `route` 时，必须同时提供目标出站的标签，也就是 `outbound`。

`outbound` 不是出站协议名称，而是 `outbounds` 数组中某个对象的 `tag`。例如出站对象的标签写成 `proxy`，规则中就必须使用 `"outbound": "proxy"`，不能写成不存在的名称。

## 二、最常用的 action：route

### 1. 让指定域名走某个出站

这是最常见的写法。下面的完整片段让 `example.com` 及其子域名使用 `proxy` 出站，其他流量交给 `direct`：

```json
{
  "outbounds": [
    {
      "type": "direct",
      "tag": "direct"
    },
    {
      "type": "http",
      "tag": "proxy",
      "server": "192.0.2.10",
      "server_port": 8080
    }
  ],
  "route": {
    "rules": [
      {
        "domain_suffix": ["example.com"],
        "action": "route",
        "outbound": "proxy"
      }
    ],
    "final": "direct"
  }
}
```

上例中的 `192.0.2.10` 属于文档示例地址段，不能直接当作真实代理服务器使用。实际使用时，应把 `server`、`server_port` 和出站类型替换为订阅或服务提供方给出的真实配置。使用边界云加速提供的 sing-box 订阅时，通常应优先将订阅导入客户端，再根据客户端实际生成的出站标签编写规则，避免手工猜测标签名称。

### 2. `route` 与 `route.final` 的区别

`action: route` 只对当前规则命中的请求生效；`route.final` 则是没有更早规则匹配时使用的默认出站。官方 Route 文档将 `final` 定义为默认出站标签，如果为空则使用第一个出站。([sing-box.sagernet.org](https://sing-box.sagernet.org/configuration/route/))

例如：

```json
{
  "route": {
    "rules": [
      {
        "domain_suffix": ["example.com"],
        "action": "route",
        "outbound": "proxy"
      }
    ],
    "final": "direct"
  }
}
```

这表示：命中 `example.com` 的请求走 `proxy`；没有命中该规则的请求走 `direct`。如果把 `final` 错写成不存在的标签，或者把 `outbound` 写成不存在的标签，配置可能无法正常启动或规则无法按预期工作，因此排查时应先核对标签是否逐字一致。

## 三、`hijack-dns`：把匹配到的 DNS 请求交给 sing-box DNS 模块

`hijack-dns` 的配置形式如下：

```json
{
  "route": {
    "rules": [
      {
        "inbound": ["mixed-in"],
        "port": [53],
        "action": "hijack-dns"
      }
    ]
  }
}
```

官方 Rule Action 文档说明，`hijack-dns` 会把 DNS 请求劫持到 sing-box 的 DNS 模块处理；该动作本身不需要填写 `outbound`。([sing-box.sagernet.org](https://sing-box.sagernet.org/configuration/route/rule_action/))

需要注意，`hijack-dns` 不是“把 DNS 请求发送到某个代理出站”的写法。DNS 使用哪个服务器、如何匹配 DNS 规则，应由顶层 `dns` 配置和 DNS 规则决定。若只是希望普通 TCP、UDP 请求通过代理，应使用 `action: route`，不要把所有流量误写成 `hijack-dns`。

## 四、`reject`：拒绝命中的连接

如果目标是阻止某类请求，可以使用 `reject`：

```json
{
  "route": {
    "rules": [
      {
        "domain_suffix": ["ads.example"],
        "action": "reject",
        "method": "drop"
      }
    ],
    "final": "direct"
  }
}
```

`reject` 不需要 `outbound`。官方文档列出了 `default` 和 `drop` 等方法：对 TCP、UDP 请求，`default` 会使用相应的拒绝响应，`drop` 则直接丢弃数据包；具体行为还会受到连接类型和 TUN 场景影响。([sing-box.sagernet.org](https://sing-box.sagernet.org/configuration/route/rule_action/))

如果只是想让请求绕过代理并直连，不应使用 `reject`，而应使用：

```json
{
  "domain_suffix": ["example.com"],
  "action": "route",
  "outbound": "direct"
}
```

## 五、`sniff`：先识别协议，再继续使用后续规则

`sniff` 用于协议嗅探，例如让 sing-box 尝试获取连接中的协议元数据：

```json
{
  "route": {
    "rules": [
      {
        "inbound": ["mixed-in"],
        "action": "sniff",
        "sniffer": ["http", "tls"]
      }
    ]
  }
}
```

官方文档说明，`sniff` 执行协议嗅探；默认会启用全部可用嗅探器，也可以通过 `sniffer` 指定嗅探器。([sing-box.sagernet.org](https://sing-box.sagernet.org/configuration/route/rule_action/)) 在 TUN、WireGuard 或 Tailscale 等 L3 入站的 pre-match 阶段，TCP 连接可能因为尚未取得足够数据而在嗅探动作处停止继续匹配；UDP 则可能基于首个数据包继续匹配。([sing-box.sagernet.org](https://sing-box.sagernet.org/configuration/shared/pre-match/))

因此，不要把 `sniff` 当成出站动作。它的作用是补充协议识别信息，后续仍需要合适的路由规则或默认出站来处理连接。

## 六、如何检查 action 配置是否写对

### 1. 检查动作与字段是否对应

| action | 是否需要 outbound | 典型用途 |
|---|---:|---|
| `route` | 是 | 将请求交给指定出站 |
| `hijack-dns` | 否 | 将 DNS 请求交给 sing-box DNS 模块 |
| `reject` | 否 | 拒绝命中的连接 |
| `sniff` | 否 | 识别协议或连接元数据 |

这张表只针对本文讨论的 `action` 字段。`route` 的 `outbound` 必须是已经定义的出站标签；其他动作不要为了“补全格式”而随意添加 `outbound`。各动作的字段要求以对应版本的官方文档为准。([sing-box.sagernet.org](https://sing-box.sagernet.org/configuration/route/rule/))

### 2. 检查规则是否真的能命中

如果配置语法正确但行为不符合预期，按以下顺序检查：

1. `action` 是否位于具体的 `route.rules` 规则对象内；
2. 匹配字段是否写对，例如 `domain` 是完整域名，`domain_suffix` 是域名后缀；
3. `outbound` 标签是否与 `outbounds[].tag` 完全一致；
4. `route.final` 是否把未命中的请求交给了另一个出站；
5. 是否存在更早的规则已经匹配，导致当前规则没有机会生效；
6. 是否把 `hijack-dns`、`reject` 或 `sniff` 错当成需要出站标签的动作。

### 3. 用最小配置逐步增加规则

排查时不要一次粘贴整份复杂订阅配置。可以先保留一个出站、一个匹配条件和一个 `action: route`，确认基本行为后，再逐步加入规则集、DNS、TUN 和其他动作。这样更容易判断问题来自动作字段、匹配条件还是出站定义。

## 常见问题

### Q1：`action: route` 一定要写 `outbound` 吗？

要。官方文档将 `route` 的 `outbound` 标记为必填字段，它必须指向一个已经存在的出站标签。若希望直连，就填写 `direct` 等实际存在的标签，而不是省略字段。

### Q2：为什么旧配置直接写 `outbound`，新配置却要求 `action`？

sing-box 文档已将规则中的旧式 `outbound` 标记为弃用，并说明它已经移动到 Rule Action。迁移时应改成 `"action": "route"` 加 `"outbound": "目标标签"`，不要同时保留两套写法。([sing-box.sagernet.org](https://sing-box.sagernet.org/configuration/route/rule/))

### Q3：`hijack-dns` 为什么不能填写代理节点名称？

因为 `hijack-dns` 的语义是把 DNS 请求交给 sing-box DNS 模块，而不是直接选择某个代理出站。DNS 请求后续使用哪个 DNS 服务器，应检查顶层 `dns` 配置以及相关 DNS 规则。

### Q4：使用 `reject` 后，为什么有时表现为超时，有时马上失败？

这与 `method`、连接类型、是否经过 TUN，以及请求是否已经建立有关。官方文档列出的 `default` 与 `drop` 行为不同；`drop` 通常不会主动返回拒绝响应，因此客户端可能表现为等待超时。([sing-box.sagernet.org](https://sing-box.sagernet.org/configuration/route/rule_action/))

### Q5：规则写对了，但没有生效，是否说明 action 错了？

不一定。应先确认规则条件是否命中、规则顺序是否合适、出站标签是否存在，以及请求是否实际经过当前入站。对于 TUN 等 L3 场景，还要注意 pre-match 阶段可获得的信息有限；官方文档明确说明，某些动作需要更多连接数据时，pre-match 会在该动作处停止。([sing-box.sagernet.org](https://sing-box.sagernet.org/configuration/shared/pre-match/))

## 参考资料

- https://sing-box.sagernet.org/configuration/route/rule/
- https://sing-box.sagernet.org/configuration/route/rule_action/
- https://sing-box.sagernet.org/configuration/route/
- https://sing-box.sagernet.org/configuration/shared/pre-match/

## 关于 边界云加速

边界云加速提供跨平台网络连接与订阅使用服务，支持在常见客户端中导入相应配置。具体客户端兼容性、订阅格式和使用说明，请以官网公布的信息为准。

官网：https://www.bianjiehub.com/