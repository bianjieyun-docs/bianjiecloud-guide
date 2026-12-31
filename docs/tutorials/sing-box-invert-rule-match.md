> 本文由 [边界云加速](https://www.bianjiehub.com/) 整理，更新于 2026-12-02。

# sing-box invert 怎么配置？反向匹配规则与排查教程

**一句话结论：**`invert` 用于反转当前规则的匹配结果，`true` 表示“原本匹配的变为不匹配，原本不匹配的变为匹配”，它不会自动改变出站标签，也不会把 `proxy` 变成 `direct`。

## 适用场景

本文适合以下情况：

- 想匹配“不属于某个域名范围”的流量；
- 想在 `logical` 规则中实现“命中 A 且不命中 B”；
- 使用 `invert: true` 后，发现流量仍然没有按照预期分流；
- 希望用一个不依赖远程规则集的最小配置验证反向匹配语义。

本文只处理路由规则及其 `logical` 子规则中的 `invert` 字段，不展开 DNS、TUN、规则集下载或其他路由字段。官方文档将 `invert` 定义为反转匹配结果；sing-box 的规则实现会在计算内部匹配结果后应用反向判断，官方测试也覆盖了普通规则和逻辑规则中的反向匹配。([sing-box 官方规则文档](https://github.com/SagerNet/sing-box/blob/testing/docs/configuration/route/rule.md)) ([规则实现源码](https://github.com/SagerNet/sing-box/blob/testing/route/rule/rule_abstract.go)) ([官方单元测试](https://github.com/SagerNet/sing-box/blob/testing/route/rule/rule_abstract_test.go))

## 1. `invert` 的基本含义

先看一条普通域名规则：

```json
{
  "domain_suffix": ["example.com"],
  "invert": false,
  "action": "route",
  "outbound": "direct"
}
```

这条规则的含义是：目标域名属于 `example.com` 或其子域名时，规则匹配成功，并通过 `route` 动作交给名为 `direct` 的出站。

如果改成：

```json
{
  "domain_suffix": ["example.com"],
  "invert": true,
  "action": "route",
  "outbound": "direct"
}
```

判断过程就变成：

1. 先判断域名是否匹配 `domain_suffix`；
2. 再将判断结果反转；
3. 属于 `example.com` 的目标不再满足此规则；
4. 不属于 `example.com` 的目标反而满足此规则。

这里被反转的是**整条规则的匹配结果**，不是数组中的某个域名，也不是 `action` 或 `outbound` 字段。`outbound` 仍然只是目标出站的标签，必须与配置中已经定义的出站标签一致。`route` 动作负责将连接路由到指定出站，这一点与 `invert` 是两个不同层面的功能。([规则字段文档](https://github.com/SagerNet/sing-box/blob/testing/docs/configuration/route/rule.md)) ([规则动作文档](https://github.com/SagerNet/sing-box/blob/testing/docs/configuration/route/rule_action.md))

## 2. 用 `invert` 匹配“不属于某个域名”的流量

下面是一份可以直接作为结构参考的完整配置。它只使用本地定义的 `direct` 和 `block` 出站，不依赖任何外部规则集标签：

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
        "domain_suffix": ["example.com"],
        "invert": true,
        "action": "route",
        "outbound": "block"
      }
    ],
    "final": "direct"
  }
}
```

这份配置的实际逻辑如下：

- 访问 `example.com` 或其子域名时，原始域名条件为真；经过 `invert: true` 后，当前规则不匹配，因此继续处理后续路由逻辑；
- 访问不属于 `example.com` 的域名时，原始域名条件为假；经过反转后，当前规则匹配，进入 `block`；
- 没有被规则处理的连接，使用 `final` 指定的 `direct`。

需要特别注意，规则匹配与最终动作是两个阶段。`invert` 只决定当前规则是否命中；命中后执行什么动作，由 `action` 和相关动作字段决定。规则没有命中时，也不会自动执行当前规则中的 `outbound`，而是继续检查后续规则或使用 `final`。规则的顺序同样重要：如果更早的一条规则已经匹配，后面的 `invert` 规则可能不会获得处理机会。官方路由规则文档和规则实现分别描述了字段语义与匹配过程。([官方规则文档](https://github.com/SagerNet/sing-box/blob/testing/docs/configuration/route/rule.md)) ([规则实现源码](https://github.com/SagerNet/sing-box/blob/testing/route/rule/rule_abstract.go))

## 3. 在 `logical` 规则中反转一个子条件

`invert` 也可以写在 `logical` 规则的子规则中。下面的配置不使用 `rule_set`，因此不会遇到外部规则集标签未定义的问题：

```json
{
  "route": {
    "rules": [
      {
        "type": "logical",
        "mode": "and",
        "rules": [
          {
            "domain_suffix": ["example.com"]
          },
          {
            "port": [443],
            "invert": true
          }
        ],
        "action": "route",
        "outbound": "direct"
      }
    ],
    "final": "block"
  }
}
```

这条逻辑规则可以写成：

```text
域名属于 example.com AND 目标端口不是 443
```

判断顺序是：

1. 第一个子规则判断域名是否匹配 `example.com`；
2. 第二个子规则先判断端口是否为 `443`；
3. `invert: true` 将端口判断结果反转；
4. `mode: "and"` 要求两个子规则都为真；
5. 两个条件都满足时，logical 规则才匹配并执行 `route` 动作。

这里的 `invert` 属于第二个子规则，只反转“端口为 443”这一项。如果把 `invert` 放到外层 `logical` 对象中，含义就会变成先计算整个 `domain_suffix AND port`，再反转整个逻辑表达式。两种写法不要混淆。

例如，下面的结构表示反转整个逻辑结果：

```json
{
  "type": "logical",
  "mode": "and",
  "rules": [
    {
      "domain_suffix": ["example.com"]
    },
    {
      "port": [443]
    }
  ],
  "invert": true,
  "action": "route",
  "outbound": "direct"
}
```

可以用布尔表达式理解为：

```text
NOT (域名属于 example.com AND 目标端口是 443)
```

官方源码中的逻辑规则实现会先按照 `and` 或 `or` 汇总子规则结果，再根据 logical 自身的 `invert` 决定是否反转；官方测试也验证了在 `and` 逻辑中对子规则设置反向匹配后的结果。([逻辑规则实现源码](https://github.com/SagerNet/sing-box/blob/testing/route/rule/rule_abstract.go)) ([官方逻辑规则测试](https://github.com/SagerNet/sing-box/blob/testing/route/rule/rule_abstract_test.go)) ([规则字段文档](https://github.com/SagerNet/sing-box/blob/testing/docs/configuration/route/rule.md))

## 4. `and` 与 `or` 中的常见差异

### `and` 模式

`and` 要求所有子规则都匹配。例如：

```json
{
  "type": "logical",
  "mode": "and",
  "rules": [
    {
      "domain_suffix": ["example.com"]
    },
    {
      "port": [443],
      "invert": true
    }
  ],
  "action": "route",
  "outbound": "direct"
}
```

它表示“属于 `example.com`，并且端口不是 443”。只要域名不匹配，或者端口为 443，整个 logical 规则就不会匹配。

### `or` 模式

`or` 只要求一个子规则匹配：

```json
{
  "type": "logical",
  "mode": "or",
  "rules": [
    {
      "domain_suffix": ["example.com"]
    },
    {
      "port": [443],
      "invert": true
    }
  ],
  "action": "route",
  "outbound": "direct"
}
```

这条规则可以理解为：

```text
域名属于 example.com OR 目标端口不是 443
```

由于第二个条件覆盖面可能很大，`or` 与 `invert` 组合时容易造成“几乎所有连接都命中”的结果。排查时应分别列出每个子规则的原始条件和反转后的条件，再判断逻辑组合是否符合预期。

## 5. 排查 `invert` 不生效的方法

### 第一步：确认字段类型

`invert` 应写成 JSON 布尔值：

```json
"invert": true
```

不要写成字符串：

```json
"invert": "true"
```

也不要使用数字代替：

```json
"invert": 1
```

如果配置由订阅转换器或客户端生成，先检查最终导入客户端的 JSON 内容，而不要只看转换前的模板。

### 第二步：确认规则是否真的有机会执行

检查当前规则之前是否已经存在更早的匹配规则，尤其是没有具体条件、范围过大的规则。可以暂时保留一条测试规则和一个 `final`，减少其他规则对判断的干扰。

### 第三步：确认匹配字段是否可用

`domain_suffix` 依赖目标域名，`port` 依赖目标端口。测试时如果连接信息没有包含预期的域名，或者实际连接使用的端口不是配置中的端口，规则自然不会按照预想结果命中。不要仅凭网页能否打开来推断规则结果，应结合 debug 日志和最小配置观察。

### 第四步：分别测试正例和反例

以 `domain_suffix` 为例，至少准备两个目标：一个属于 `example.com` 的域名，以及一个明显不属于该后缀的域名。对于端口条件，则分别测试配置中的端口和其他端口。只有正例、反例都符合预期，才能确认 `invert` 的语义和规则顺序没有问题。

如果使用边界云加速生成的订阅配置进行测试，建议先复制一份本地配置，只保留必要的出站、入站和一条 `invert` 规则，再逐步合并其他路由规则。这样可以避免把订阅中的规则顺序、动作或标签问题误判为 `invert` 字段问题。

## 常见问题

### 1. `invert: true` 会把代理改成直连吗？

不会。`invert` 只改变规则是否匹配，不会自动修改 `action`、`outbound` 或 `final`。如果反转后规则不再命中，sing-box 会继续处理后续规则；最终使用哪个出站，取决于后续规则和最终路由配置。

### 2. `invert` 应该写在 `rules` 数组外还是里面？

取决于你要反转的范围。写在普通规则对象中，反转该规则；写在 `logical.rules` 的子规则中，只反转该子条件；写在 `logical` 对象中，则反转整个逻辑表达式。建议先写出 `A`、`B` 和 `NOT` 的布尔表达式，再决定字段位置。

### 3. 为什么规则格式正确，但流量仍然没有按预期分流？

格式正确只说明配置结构能够被解析，不代表规则一定会命中。优先检查规则顺序、目标域名或端口是否真实可用、`outbound` 标签是否存在，以及前面是否有更早的规则已经处理连接。

### 4. 可以在示例中直接写任意 `rule_set` 标签吗？

不可以。`rule_set` 中引用的标签必须与配置里实际定义的规则集对应，不能把示例名称当成 sing-box 内置标签。为了验证 `invert` 本身，本文示例使用 `domain_suffix` 和 `port`，避免依赖未定义的规则集。

### 5. 普通规则和 `logical` 子规则的 `invert` 是同一个字段吗？

它们都表示反转匹配结果，但作用对象不同：普通规则反转当前规则，logical 子规则反转该子规则。最终结果还会受到 `and`、`or` 以及规则外层 `invert` 的影响。

## 参考资料

- https://github.com/SagerNet/sing-box/blob/testing/docs/configuration/route/rule.md
- https://github.com/SagerNet/sing-box/blob/testing/docs/configuration/route/rule_action.md
- https://github.com/SagerNet/sing-box/blob/testing/route/rule/rule_abstract.go
- https://github.com/SagerNet/sing-box/blob/testing/route/rule/rule_abstract_test.go

## 关于 边界云加速

边界云加速提供跨平台代理订阅与客户端使用教程，覆盖常见桌面端和移动端配置场景。更多服务说明请访问官网：https://www.bianjiehub.com/