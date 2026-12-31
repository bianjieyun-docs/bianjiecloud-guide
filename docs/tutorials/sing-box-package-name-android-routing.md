> 本文由 [边界云加速](https://www.bianjiehub.com/) 整理，更新于 2026-12-31。

# sing-box package_name 怎么配置？Android 按应用分流教程

## 一句话结论

在 Android 图形客户端中，可以在 `route.rules` 里使用 `package_name` 按应用包名匹配流量，再通过 `outbound` 指定代理或直连；该字段适合做单个应用分流，但是否能识别到包名还取决于客户端权限、系统版本和具体流量来源。([sing-box.sagernet.org](https://sing-box.sagernet.org/en/docs/configuration/route/rule/))

## 适用场景

本文只讲一个字段：`route.rules[*].package_name`。它适合以下 Android 场景：

- 只让某个浏览器、聊天软件或办公应用走代理；
- 让指定应用保持直连，避免所有应用都进入同一条线路；
- 在 TUN 接管后，按 Android 应用包名进行路由；
- 排查“规则写了但应用仍然走默认出站”的问题。

`package_name` 使用 Android 应用的包名进行匹配，例如 Chrome 常见包名为 `com.android.chrome`。它不是应用显示名称，也不是 APK 文件名。sing-box 官方路由规则文档将 `package_name` 定义为 Android 包名匹配条件；官方 Android 功能说明也将它列为可用的 Route/DNS rule option。([sing-box.sagernet.org](https://sing-box.sagernet.org/en/docs/configuration/route/rule/))

需要注意，本文不讨论 `process_name`、`process_path` 或其他匹配字段。将多个条件混在同一篇排查时，容易无法判断究竟是包名识别失败，还是规则顺序、出站标签配置错误。

## 分步骤配置

### 第 1 步：确认客户端具备 Android 按应用路由能力

`package_name` 主要用于 Android 图形客户端或基于 Android VPN/TUN 的运行环境。官方 Android 功能表显示，`package_name` 可用，而 `process_name`、`process_path` 和 `process_path_regex` 在 Android 客户端中受权限限制，不应将它们混用来替代应用包名匹配。([sing-box.sagernet.org](https://sing-box.sagernet.org/clients/android/features/))

如果你使用的是通过边界云加速导入的 sing-box 配置，先确认客户端已经成功启动 TUN/VPN，并且当前配置中的出站标签确实存在；仅把规则文本粘贴进去，并不会自动创建代理出站。

### 第 2 步：准备真实的 Android 包名

`package_name` 的值应填写应用的 Android 包名。下面使用 Chrome 的常见包名作为可直接阅读的示例：

```json
{
  "package_name": [
    "com.android.chrome"
  ],
  "action": "route",
  "outbound": "proxy"
}
```

上面这段是一个 `route.rules` 数组元素。`com.android.chrome` 是匹配条件，`proxy` 是出站标签；`proxy` 必须与现有配置中某个出站的 `tag` 完全一致，大小写也要一致。sing-box 源码会在构造默认路由规则时读取 `PackageName`，并创建对应的包名匹配项，因此字段位置应放在路由规则对象中，而不是放在 `outbounds` 或 `dns.servers` 对象里。([github.com](https://github.com/SagerNet/sing-box/blob/testing/route/rule/rule_headless.go))

如果你要让 Chrome 直连，可以把出站标签改为现有配置中的直连标签，例如：

```json
{
  "package_name": [
    "com.android.chrome"
  ],
  "action": "route",
  "outbound": "direct"
}
```

这里的 `direct` 同样必须是配置中已经存在的出站标签。不要把应用名称写成 `Chrome`，也不要把订阅名称、节点名称直接填到 `package_name` 中。

### 第 3 步：放入 route.rules

将规则放到现有配置的 `route.rules` 数组中。一个可合并到已有配置的完整路由片段如下：

```json
{
  "route": {
    "rules": [
      {
        "package_name": [
          "com.android.chrome"
        ],
        "action": "route",
        "outbound": "proxy"
      }
    ],
    "final": "direct"
  }
}
```

这个片段表达的逻辑是：识别为 `com.android.chrome` 的流量使用 `proxy`，没有匹配到该规则的其他流量使用 `direct`。如果你的配置已经有 `route.rules` 或 `route.final`，应当合并数组内容，而不是重复创建两个同名的 `route` 对象。

规则顺序也很重要。sing-box 会按路由规则列表处理匹配，因此应将应用包名规则放在可能提前处理同一流量的宽泛规则之前。若前面的规则已经把流量路由到其他出站，后面的 `package_name` 规则就可能没有机会产生预期效果。

### 第 4 步：检查 JSON 结构

保存配置后，先检查 JSON 结构和 sing-box 配置格式。`package_name` 应位于 `route.rules` 的单条规则中，典型层级如下：

```text
route
└── rules
    └── package_name
```

常见结构错误包括：

- 把 `package_name` 写成字符串，而不是字符串数组；
- 把规则放进 `outbounds`；
- `action` 使用了与当前配置不匹配的写法；
- `outbound` 写成不存在的标签；
- 在已有 `route.rules` 外又嵌套了一层 `route`。

如果客户端提供配置检查功能，先执行检查，再启动 VPN。配置检查通过只说明结构和字段能够被解析，不等于 Android 一定能取得每条连接对应的包名；实际匹配还需要结合客户端权限和运行日志判断。源码中可以看到，`package_name` 会被加入默认规则的匹配项，但 Android 端能否提供包名信息属于运行环境问题。([github.com](https://github.com/SagerNet/sing-box/blob/testing/route/rule/rule_headless.go))

### 第 5 步：用日志确认是否匹配

启动配置后，打开客户端日志，访问一个能够产生新连接的页面。观察日志中是否出现应用包名、规则命中或最终出站信息。

排查时建议按以下顺序操作：

1. 完全停止 VPN 或 sing-box 服务；
2. 重新启动配置；
3. 关闭 Chrome 后重新打开；
4. 访问一个新域名，避免旧连接复用；
5. 对照日志确认流量最终进入 `proxy` 还是 `direct`。

如果修改规则后只刷新网页，已有的 HTTP/3、HTTP/2 或长连接可能继续复用旧连接，导致你误以为新规则没有生效。重启应用和 VPN 后再测试，更容易得到清晰结果。

## 常见问题

### 1. `package_name` 写了应用名称，为什么不匹配？

因为该字段匹配的是 Android 包名，不是桌面上显示的应用名称。例如显示名称为 Chrome 时，规则中应使用 `com.android.chrome` 这样的包名。包名必须完整、区分大小写，并放在数组中。可以从 Android 应用管理工具、客户端的应用列表或系统调试信息中核对实际包名，不要根据应用名称自行猜测。

### 2. 配置检查通过，但应用仍然走 `final`，怎么办？

先检查三点：第一，`package_name` 是否位于 `route.rules`；第二，`outbound` 标签是否真实存在；第三，规则前面是否有更宽泛的规则先匹配了流量。随后重启 VPN 和目标应用，再观察新连接的日志。

还要区分“规则未命中”和“规则命中但出站不可用”。如果日志显示应用包名已经被识别，但最终仍进入默认出站，应优先检查规则顺序和 `outbound` 标签。如果完全没有包名信息，则应检查 Android 客户端权限、VPN/TUN 状态以及当前版本的实现限制。官方文档明确提示，Google Play 版本可能因为 `QUERY_ALL_PACKAGES` 权限限制，需要 Shizuku、Root 或 Xposed 才能使用按应用代理和 `package_name` 规则。([sing-box.sagernet.org](https://sing-box.sagernet.org/clients/android/features/))

### 3. 为什么有些应用能按包名分流，有些应用不行？

Android 系统并不保证每一条连接都能被客户端取得所属应用信息。官方 Android 文档说明，系统 DNS 查询通常由 `netd` 代替应用发出，因此 DNS 规则中看不到原始应用，需要在 `route.rules` 中使用 `package_name` 处理应用级路由。即使如此，特殊网络接口、系统组件、应用自身的网络实现或权限限制仍可能导致包名无法识别。([sing-box.sagernet.org](https://sing-box.sagernet.org/clients/android/features/))

因此，不能把“某个应用能匹配”直接推断为“所有应用都能匹配”。对异常应用，应先使用普通 TCP/UDP 新连接进行测试，并查看日志中是否出现包名信息。

### 4. `package_name` 能否写多个应用？

可以在同一个数组中写多个真实包名，例如：

```json
{
  "package_name": [
    "com.android.chrome",
    "com.google.android.youtube"
  ],
  "action": "route",
  "outbound": "proxy"
}
```

这表示同一条规则同时匹配列出的应用。若不同应用需要不同出站，应拆成多条规则，并把更具体的规则放在前面。不要把应用显示名称、通配符或逗号分隔的单个字符串当作多个包名。

### 5. 使用 Android 官方应用商店版本时，为什么会提示权限不足？

sing-box 官方 Android 功能说明指出，Google Play 版本不能直接申请 `QUERY_ALL_PACKAGES`，因此按应用代理和 `package_name` 规则可能需要额外的 Shizuku、Root 或 Xposed 支持。这个限制不是把 JSON 改成其他写法就能解决的；应先确认客户端分发渠道、授权状态和 Android 系统权限。([sing-box.sagernet.org](https://sing-box.sagernet.org/clients/android/features/))

## 参考资料

- https://sing-box.sagernet.org/en/docs/configuration/route/rule/
- https://sing-box.sagernet.org/configuration/route/rule/
- https://sing-box.sagernet.org/clients/android/features/
- https://github.com/SagerNet/sing-box/blob/testing/route/rule/rule_headless.go
- https://github.com/SagerNet/sing-box/blob/testing/option/route.go
- https://github.com/SagerNet/sing-box/issues/4009

## 关于 边界云加速

边界云加速提供跨平台客户端与订阅使用说明，帮助用户完成配置导入、连接排查和常见网络问题定位。更多平台信息请访问官网：https://www.bianjiehub.com/