> 本文由 [边界云加速](https://www.bianjiehub.com/) 整理，更新于 2027-01-01。

# sing-box rule_set_ip_cidr_match_source 怎么配置？按来源 IP 匹配规则集

## 一句话结论

在 `route.rules` 的规则对象中设置 `rule_set_ip_cidr_match_source: true`，可以让该规则引用的规则集中的 `ip_cidr` 条目匹配连接的来源 IP，而不是目标 IP。要真正验证这一行为，sing-box 必须通过能够接收局域网客户端连接的入站监听地址提供代理服务；如果入站仍然只监听 `127.0.0.1`，局域网设备无法连接，测试也不会得到预期结果。官方路由文档、配置 Schema、规则集源格式和路由匹配源码分别说明了字段定义、规则集结构及匹配实现。 ([sing-box.sagernet.org](https://sing-box.sagernet.org/configuration/route/rule/))

## 适用场景

这个字段适合网关、旁路由或局域网代理场景：

- 希望根据不同客户端的局域网地址选择不同出站；
- 已经维护了一份包含多个 `ip_cidr` 的规则集，不想在主配置中重复填写网段；
- 需要让同一份规则集中的网段作为“来源地址条件”使用；
- 连接由边界云加速提供的订阅或出站配置承载，但本机仍由 sing-box 负责接收局域网代理请求时。

它不适合用来判断目标网站的 IP 地址。如果需求是按目标地址分流，应使用普通的 `ip_cidr` 规则，或不要启用 `rule_set_ip_cidr_match_source`。

需要注意，来源 IP 是 sing-box 从入站连接中看到的地址。如果客户端通过 NAT、容器网络或其他代理层连接，实际匹配到的地址可能不是终端设备原始的局域网地址。

## 分步骤配置

### 1. 先确认测试拓扑

下面的示例假设：

- 运行 sing-box 的设备位于局域网，地址为 `192.168.10.2`；
- 局域网客户端地址为 `192.168.10.20`；
- sing-box 通过 `mixed` 入站监听 `2080` 端口；
- 客户端的 SOCKS5 或 HTTP 代理地址填写为 `192.168.10.2:2080`。

这里的关键不是某个固定网段，而是**客户端必须从局域网地址连接到 sing-box 的监听地址**。如果客户端和 sing-box 在同一台机器上，来源地址通常会是回环地址或本机地址，不会自动变成 `192.168.10.0/24`。

### 2. 创建包含来源网段的规则集

新建 `office-networks.json`：

```json
{
  "version": 3,
  "rules": [
    {
      "ip_cidr": [
        "192.168.10.0/24",
        "192.168.20.0/24"
      ]
    }
  ]
}
```

规则集源文件需要包含 `version` 和 `rules`。其中 `ip_cidr` 表示规则集中的 IP 网段；后续是否将这些网段作为来源地址匹配，取决于主配置中引用该规则集的规则是否设置了 `rule_set_ip_cidr_match_source`。规则集源格式的官方结构和编译方式见参考资料。 ([sing-box.sagernet.org](https://sing-box.sagernet.org/configuration/rule-set/source-format/))

### 3. 使用能够接收局域网连接的 mixed 入站

以下配置使用 `0.0.0.0` 监听所有 IPv4 地址，并设置了 SOCKS/HTTP 用户认证。`mixed` 入站同时提供 SOCKS4、SOCKS4A、SOCKS5 和 HTTP 服务；如果 `users` 为空，则不需要认证，因此不建议在局域网测试中无意暴露未认证代理。官方文档说明了 `mixed` 入站、`listen` 和 `listen_port` 的用途。 ([sing-box.sagernet.org](https://sing-box.sagernet.org/en/docs/configuration/inbound/mixed/))

```json
{
  "inbounds": [
    {
      "type": "mixed",
      "tag": "lan-mixed-in",
      "listen": "0.0.0.0",
      "listen_port": 2080,
      "users": [
        {
          "username": "lanuser",
          "password": "change-this-password"
        }
      ]
    }
  ],
  "outbounds": [
    {
      "type": "direct",
      "tag": "direct"
    },
    {
      "type": "socks",
      "tag": "proxy",
      "server": "127.0.0.1",
      "server_port": 1080
    }
  ],
  "route": {
    "rule_set": [
      {
        "type": "local",
        "tag": "office-networks",
        "path": "./office-networks.json",
        "format": "source"
      }
    ],
    "rules": [
      {
        "inbound": ["lan-mixed-in"],
        "rule_set": ["office-networks"],
        "rule_set_ip_cidr_match_source": true,
        "action": "route",
        "outbound": "proxy"
      }
    ],
    "final": "direct"
  }
}
```

这个示例可以用于验证以下逻辑：当 `192.168.10.20` 通过代理连接到 `192.168.10.2:2080` 时，规则集中的 `192.168.10.0/24` 会与来源地址匹配，连接进入 `proxy` 出站；没有命中规则的连接则使用 `final` 指定的 `direct` 出站。

示例中的 `127.0.0.1:1080` 只是一个本机 SOCKS 出站地址，必须替换为实际存在的出站服务。如果该地址没有服务监听，规则本身可以命中，但连接仍会因为出站不可用而失败。不要把“规则命中”和“出站连接成功”混为一谈。

### 4. 限制监听端口的访问范围

`0.0.0.0` 代表监听本机所有 IPv4 地址，便于局域网客户端连接，但也意味着需要使用系统防火墙或网络设备限制访问范围。至少应做到：

1. 只允许可信局域网网段访问 `2080` 端口；
2. 保留 `users` 认证，不使用空用户列表；
3. 不要将该端口直接映射到公网；
4. 修改 `listen` 或端口后，重新检查客户端填写的代理地址。

如果只想绑定某个局域网地址，也可以将 `listen` 改为运行 sing-box 设备的实际局域网 IP，例如 `192.168.10.2`。这比监听所有地址更容易控制暴露范围，但该地址必须确实存在于本机网卡上。

### 5. 在客户端设置代理并观察来源地址

在 `192.168.10.20` 这台局域网设备上，将代理设置为：

- 服务器：`192.168.10.2`；
- 端口：`2080`；
- 用户名：`lanuser`；
- 密码：配置文件中的密码。

然后访问一个测试地址或发起普通 TCP 连接。若使用日志排查，应重点确认请求是否进入 `lan-mixed-in`，以及请求失败发生在入站、路由匹配还是 `proxy` 出站阶段。

不要用浏览器显示的公网出口 IP 判断本规则是否命中。这里匹配的是 sing-box 入站看到的来源地址，而不是网站看到的公网出口地址。

### 6. 检查规则集和主配置

可以先确认以下项目：

- `office-networks.json` 位于配置文件所能访问的路径；
- `route.rule_set[*].tag` 是 `office-networks`；
- `route.rules[*].rule_set` 引用的也是 `office-networks`；
- `rule_set_ip_cidr_match_source` 位于 `route.rules[*]` 的规则对象内；
- `action` 和 `outbound` 指向当前配置中存在的对象；
- 客户端实际连接的是局域网地址，而不是 `127.0.0.1`；
- 防火墙没有拦截 `2080` 端口。

字段定义可以通过官方 Schema 核对。Schema 将 `rule_set_ip_cidr_match_source` 定义为布尔值，规则集声明则使用 `type`、`tag`、`path` 和 `format` 等字段。 ([github.com](https://github.com/SagerNet/sing-box/blob/testing/docs/schema.json))

### 7. 编译为二进制规则集（可选）

如果规则集较大，可以将源文件编译为 `.srs`：

```bash
sing-box rule-set compile --output office-networks.srs office-networks.json
```

然后将规则集声明改为：

```json
{
  "type": "local",
  "tag": "office-networks",
  "path": "./office-networks.srs",
  "format": "binary"
}
```

编译只改变规则集文件格式，不改变 `rule_set_ip_cidr_match_source` 的使用位置。规则集仍然需要在 `route.rule_set` 中声明，并在 `route.rules[*].rule_set` 中引用。官方规则集文档明确区分了 `source` 和 `binary` 两种格式。 ([sing-box.sagernet.org](https://sing-box.sagernet.org/configuration/rule-set/source-format/))

## 常见问题

### 1. 为什么原来的 `127.0.0.1` 入站无法测试局域网来源 IP？

因为 `127.0.0.1` 是回环地址，只能供本机访问。局域网客户端访问 `192.168.10.2:2080` 时，连接不会到达只监听 `127.0.0.1` 的服务。要测试来源网段，应让入站监听实际局域网地址或 `0.0.0.0`，并同步检查防火墙和客户端代理设置。

### 2. 监听改成 `0.0.0.0` 后仍然无法连接，应该检查什么？

先在运行 sing-box 的设备上确认端口是否成功监听，再从客户端测试网络连通性。随后检查系统防火墙是否允许局域网访问、客户端是否填写了正确的局域网 IP、端口和认证信息。如果服务进程没有启动成功，监听地址本身不会产生可用代理端口。

### 3. 为什么配置命中了规则，但连接仍然失败？

`rule_set_ip_cidr_match_source` 只负责改变规则集内 `ip_cidr` 的匹配对象，不负责创建出站或修复出站连接。需要分别检查：规则是否命中、`proxy` 出站是否存在、出站服务器地址和端口是否可达，以及上游服务是否要求其他认证参数。

### 4. 为什么来源地址不是客户端的 `192.168.10.20`？

如果客户端与 sing-box 之间经过路由器 NAT、容器端口转发、二级代理或其他中间层，sing-box 看到的可能是中间设备地址。此时应以 sing-box 入站实际记录到的来源地址为准，并相应调整 CIDR；不要直接把网站显示的公网 IP 写入规则集。

### 5. `ip_cidr` 写在主路由规则中和写在规则集中有什么区别？

主规则中的 `ip_cidr` 通常用于匹配目标 IP；使用 `source_ip_cidr` 可以直接匹配来源 IP。规则集中的 `ip_cidr` 默认不等同于来源 IP，只有引用规则集的规则设置 `rule_set_ip_cidr_match_source: true` 时，才按来源 IP 方向处理。该字段不是全局开关，只影响包含它的规则对象。

### 6. 是否可以把代理端口直接暴露到公网？

不建议。`mixed` 入站同时提供多种代理协议，若没有认证或访问控制，可能被未授权设备使用。应限制防火墙来源范围、设置认证，并遵守当地法律法规。

## 参考资料

- https://sing-box.sagernet.org/configuration/route/rule/
- https://github.com/SagerNet/sing-box/blob/testing/docs/schema.json
- https://github.com/SagerNet/sing-box/blob/testing/route/rule/rule_abstract.go
- https://sing-box.sagernet.org/configuration/rule-set/
- https://sing-box.sagernet.org/configuration/rule-set/source-format/
- https://sing-box.sagernet.org/configuration/inbound/mixed/
- https://sing-box.sagernet.org/configuration/shared/listen/

## 关于 边界云加速

边界云加速提供网络连接与订阅使用相关服务，本文仅介绍 sing-box 的规则集和来源 IP 匹配配置，不代表第三方软件官方立场。更多信息请访问 https://www.bianjiehub.com/%E3%80%82