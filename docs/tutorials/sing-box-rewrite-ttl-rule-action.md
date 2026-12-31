> 本文由 [边界云加速](https://www.bianjiehub.com/) 整理，更新于 2026-12-22。

# sing-box rewrite_ttl 怎么配置？DNS 规则动作对象写法与检查方法

一句话结论：在当前 sing-box DNS 规则格式中，`rewrite_ttl` 应放在 `action` 对象内，与 `server`、`disable_cache` 等动作参数处于同一层级；不要再把它写成 DNS 规则的顶层字段。

## 适用场景

当你已经为某个域名配置了 DNS 分流，但查询结果中的 TTL 没有按预期变化，或者执行 `sing-box check` 时出现未知字段、类型不匹配等错误，可以重点检查 `rewrite_ttl` 的嵌套层级。

本文适用于以下情况：

- 需要只修改某条 DNS 规则返回结果的 TTL；
- 从旧版配置迁移到当前 DNS Rule Action 写法；
- 使用订阅生成的 sing-box 配置，并需要核对局部 DNS 规则；
- 想区分“配置结构错误”和“规则没有命中”这两类问题。

sing-box 使用 JSON 作为配置文件格式，官方配置文档将 DNS 规则动作单独定义为对象。当前官方 DNS Rule 文档还将规则顶层的 `server`、`disable_cache`、`rewrite_ttl` 等旧字段标记为已弃用，并说明这些字段已经移动到 DNS Rule Action。([sing-box.sagernet.org](https://sing-box.sagernet.org/zh/configuration/))

## 一、正确理解 `action` 的层级

容易出错的地方是把旧格式和当前格式混在一起。当前规则应由两部分组成：

1. 规则匹配条件，例如 `domain`、`domain_suffix` 或其他官方支持的匹配字段；
2. `action` 动作对象，其中再写入动作类型和动作参数。

因此，当前格式不是下面这种写法：

```json
{
  "domain_suffix": ["example.com"],
  "action": "route",
  "server": "dns-remote",
  "rewrite_ttl": 60
}
```

问题在于，`action` 被写成了字符串，`server` 和 `rewrite_ttl` 也位于规则顶层。按照当前 DNS Rule Action 结构，应改为：

```json
{
  "domain_suffix": ["example.com"],
  "action": {
    "action": "route",
    "server": "dns-remote",
    "rewrite_ttl": 60
  }
}
```

这里有两个同名但层级不同的 `action`：外层的 `action` 是 DNS 规则属性，值是一个对象；对象内部的 `action` 才是动作类型，当前示例使用 `route`。`server` 和 `rewrite_ttl` 都属于这个动作对象。官方 schema 将 `DNSRuleAction` 定义为对象，并在 `route` 动作中列出 `server`、`disable_cache` 和 `rewrite_ttl` 等字段。([github.com](https://github.com/SagerNet/sing-box/blob/testing/docs/schema.json))

## 二、可直接参考的完整 DNS 配置片段

下面示例包含 DNS 服务器、规则和默认服务器。它展示的是一个完整的 `dns` 配置对象，实际使用时应把它合并到现有配置，而不是盲目覆盖订阅中的全部内容。

```json
{
  "dns": {
    "servers": [
      {
        "type": "udp",
        "tag": "dns-remote",
        "server": "1.1.1.1"
      }
    ],
    "rules": [
      {
        "domain_suffix": [
          "example.com"
        ],
        "action": {
          "action": "route",
          "server": "dns-remote",
          "rewrite_ttl": 60
        }
      }
    ],
    "final": "dns-remote"
  }
}
```

这段配置的含义是：匹配以 `example.com` 结尾的域名时，使用标签为 `dns-remote` 的 DNS 服务器，并将 DNS 响应中的 TTL 重写为 `60`。没有命中该规则的请求，则使用 `dns.final` 指定的服务器。

`rewrite_ttl` 的值应使用 JSON 整数，例如 `60`，不要写成字符串 `"60"`。官方 schema 将该字段定义为非负整数，并限制在其规定的数值范围内。它只表示 DNS 响应 TTL 的重写值，不等于查询超时，也不等于关闭 DNS 缓存。([github.com](https://github.com/SagerNet/sing-box/blob/testing/docs/schema.json))

如果你使用边界云加速提供的订阅配置，建议先复制一份本地配置，再确认现有 DNS 服务器标签和规则数组，最后只修改目标规则的 `action` 对象。尤其不要把示例中的 `dns-remote` 直接当成现有标签使用；动作对象中的 `server` 必须引用配置中已经存在的 DNS 服务器标签。

## 三、不要把旧版字段继续放在规则顶层

下面这些写法属于需要重点排查的结构：

```json
{
  "domain_suffix": ["example.com"],
  "action": "route",
  "server": "dns-remote",
  "rewrite_ttl": 60,
  "disable_cache": false
}
```

当前文档将 `server`、`disable_cache` 和 `rewrite_ttl` 等字段说明为从旧的 DNS 规则位置移动到 DNS Rule Action。也就是说，迁移时应保留匹配条件，把动作参数整体移入对象：

```json
{
  "domain_suffix": ["example.com"],
  "action": {
    "action": "route",
    "server": "dns-remote",
    "rewrite_ttl": 60,
    "disable_cache": false
  }
}
```

这里的 `disable_cache` 只是为了说明同类动作参数的放置位置。如果你的目标只是验证 TTL，不要同时改变缓存策略，否则出现结果差异时，很难判断究竟是 TTL 重写、缓存命中，还是规则匹配发生了变化。当前官方文档对 `disable_cache` 的说明是禁用并保存该查询的缓存；它与 `rewrite_ttl` 负责的响应 TTL 重写不是同一件事。([github.com](https://github.com/SagerNet/sing-box/blob/testing/docs/configuration/dns/rule_action.md))

## 四、用 `sing-box check` 检查配置结构

将修改后的文件保存为 `config.json`，然后在终端执行：

```bash
sing-box check -c config.json
```

官方配置文档将 `sing-box check` 列为配置检查命令，将 `sing-box format` 列为格式化命令。检查时应使用与你实际运行客户端相同的 sing-box 程序，避免命令行版本和客户端内置版本不同而产生误判。([sing-box.sagernet.org](https://sing-box.sagernet.org/zh/configuration/))

如果需要在脚本中观察命令是否成功，可以读取当前 Shell 的返回状态。下面的写法只展示如何观察本机命令结果，不预设某个固定数字适用于所有版本或所有客户端：

```bash
sing-box check -c config.json
status=$?
printf 'exit=%s\n' "$status"
```

Windows PowerShell 可以这样执行：

```powershell
sing-box check -c .\config.json
Write-Output "exit=$LASTEXITCODE"
```

如果检查报错，先看错误中是否出现 `rewrite_ttl`、`action`、`unknown field` 或类型相关信息。对于本文这个字段，优先检查以下三点：

1. 外层规则是否写成了 `"action": { ... }`；
2. 对象内部是否写有 `"action": "route"`；
3. `rewrite_ttl` 是否与内部的 `server` 位于同一个动作对象中。

`check` 通过只能说明配置通过了当前程序的检查流程，不能证明目标域名一定命中了该规则，也不能单凭检查结果证明 DNS 响应中的 TTL 已经改变。

## 五、用实际 DNS 查询验证结果

配置检查通过后，还需要让查询请求真正经过运行中的 sing-box 实例，再观察 DNS 回答。假设 DNS 入口监听在本机 `127.0.0.1` 的端口 `53`，可以使用 `dig` 查看回答：

```bash
dig @127.0.0.1 example.com A +noall +answer
```

输出中的 TTL 通常位于域名和记录类型之间，例如：

```text
example.com.  60  IN  A  93.184.216.34
```

如果查询仍显示旧 TTL，不要马上继续修改数值，按以下顺序排查：

- `dig` 查询的地址和端口是否确实是 sing-box 的 DNS 入口；
- 查询域名是否满足 `domain_suffix` 条件；
- 实际运行的配置文件是否就是刚刚检查过的文件；
- 规则前面是否存在更早命中的规则；
- 当前请求查询的是 A、AAAA 还是其他记录类型；
- 操作系统、浏览器或应用是否仍然使用自己的 DNS 缓存。

修改后可以分别测试 A 和 AAAA：

```bash
dig @127.0.0.1 example.com A +noall +answer
dig @127.0.0.1 example.com AAAA +noall +answer
```

如果没有 `dig`，也可以使用系统或第三方 DNS 查询工具，但必须确认请求确实发往目标 DNS 入口。`rewrite_ttl` 的验证重点是最终 DNS 响应中的 TTL，而不是只看配置文件是否存在该字段。

## 常见问题

### 1. 为什么 `"action": "route"` 的写法会出错？

因为当前格式中的规则 `action` 是一个对象，而不是直接使用字符串。正确结构是 `"action": {"action": "route", ...}`。对象内部的 `action` 才用于指定 `route` 动作；`server` 和 `rewrite_ttl` 也应放在该对象中。

### 2. `rewrite_ttl` 可以继续写在 DNS 规则顶层吗？

不应把旧版写法当作当前格式使用。官方 DNS Rule 文档将规则顶层的 `rewrite_ttl` 标记为已弃用，并说明它已经移动到 DNS Rule Action。迁移时应以当前运行版本对应的官方文档和 schema 为准。([sing-box.sagernet.org](https://sing-box.sagernet.org/configuration/dns/rule/))

### 3. `rewrite_ttl` 写成 `"60"` 可以吗？

不建议。当前 schema 将它定义为整数，因此应写成 `60`，而不是字符串 `"60"`。如果配置来自订阅转换器或客户端编辑器，还应检查保存后文件是否被自动改写。

### 4. `sing-box check` 通过后，是否代表 TTL 已经生效？

不代表。配置检查和运行时验证是两件事。`check` 只能帮助发现结构或字段问题；要确认 TTL，仍需启动目标实例，让查询经过它，并使用 `dig` 或同类工具查看实际响应。

### 5. `rewrite_ttl` 和 `disable_cache` 有什么区别？

`rewrite_ttl` 处理 DNS 响应中显示的 TTL；`disable_cache` 处理该查询是否使用或保存缓存。两者都可能影响排查时观察到的结果，但不能互相替代。首次排查建议只修改 `rewrite_ttl`，保持其他缓存选项不变。

## 参考资料

- https://sing-box.sagernet.org/zh/configuration/
- https://sing-box.sagernet.org/configuration/dns/rule/
- https://github.com/SagerNet/sing-box/blob/testing/docs/configuration/dns/rule_action.md
- https://github.com/SagerNet/sing-box/blob/testing/docs/schema.json

## 关于 边界云加速

边界云加速提供跨平台网络加速与订阅使用相关服务，本文仅介绍 sing-box 配置字段的核对方法。更多平台信息与使用说明请访问 [官网](https://www.bianjiehub.com/)。