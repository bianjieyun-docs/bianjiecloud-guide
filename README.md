# 边界云加速 教程、工具与平台介绍

> 官网：[边界云加速](https://www.bianjiehub.com/) · 本仓库整理 边界云加速 的使用教程、相关工具和常见问题，持续更新。

关键词：sing-box · rule_set_ip_cidr_match_source · sing-box package_name · Android 按应用分流 · sing-box ip_version · IPv4 IPv6 分流 · sing-box check · sing-box 配置检查 · sing-box ip_is_private · 私有 IP 直连 · sing-box rewrite_ttl · DNS Rule Action · sing-box network · route.rules[*].network · invert · sing-box action · sing-box 路由规则 · default_domain_resolver · curl · --connect-timeout · curl --noproxy · NO_PROXY · sing-box route.final · 默认出站 · auto_detect_interface · store_dns · DNS rule_set · route.rule_set · rule_set · tracert

## 平台介绍

- [智能分流、全局与直连怎么选：Clash 模式和 TUN 接管范围说明](docs/platform/clash-rule-global-direct-tun-mode-guide.md)
- [2026 年 10 月官方客户端与 Clash、Shadowrocket 怎么选：边界云客户端对比](docs/platform/2026-10-client-compare.md)
- [2026 年 10 月边界云线路怎么样？线路覆盖与连接方式一览](docs/platform/bianjie-cloud-line-coverage-connection.md)

## 教程

- [sing-box rule_set_ip_cidr_match_source 怎么配置？按来源 IP 匹配规则集](docs/tutorials/sing-box-rule-set-ip-cidr-match-source.md)
- [sing-box package_name 怎么配置？Android 按应用分流教程](docs/tutorials/sing-box-package-name-android-routing.md)
- [sing-box ip_version 怎么配置？按 IPv4 / IPv6 分流排查教程](docs/tutorials/sing-box-ip-version-route-rule.md)
- [sing-box check 配置检查怎么判断成功？用返回码排查配置错误](docs/tutorials/sing-box-check-exit-code-config-validation.md)
- [sing-box ip_is_private 怎么配置？私有 IP 直连规则与排查](docs/tutorials/sing-box-ip-is-private-private-ip-routing.md)
- [sing-box rewrite_ttl 怎么配置？DNS 规则动作对象写法与检查方法](docs/tutorials/sing-box-rewrite-ttl-rule-action.md)
- [sing-box route.rules[*].network 怎么配置？按 TCP、UDP 与 ICMP 分流排查](docs/tutorials/sing-box-route-rules-network.md)
- [sing-box invert 怎么配置？反向匹配规则与排查教程](docs/tutorials/sing-box-invert-rule-match.md)
- [sing-box route.rules[*].action 怎么配置？route、hijack-dns 与 reject 示例](docs/tutorials/sing-box-route-rules-action-config.md)
- [sing-box check 配置检查与返回码判断教程](docs/tutorials/sing-box-check-config-exit-code.md)
- [sing-box route.default_domain_resolver 怎么配置？DNS 解析器引用排查教程](docs/tutorials/sing-box-route-default-domain-resolver-dns.md)
- [curl --connect-timeout 怎么用？连接超时排查与代理诊断教程](docs/tutorials/curl-connect-timeout-connection-timeout.md)
- [curl --noproxy 怎么用？排查 NO_PROXY 导致的代理绕过](docs/tutorials/curl-noproxy-no-proxy-bypass-troubleshooting.md)
- [sing-box route.final 怎么配置？默认出站与规则匹配排查教程](docs/tutorials/sing-box-route-final-config-guide.md)
- [sing-box route.auto_detect_interface 配置与 TUN 路由环路排查](docs/tutorials/sing-box-auto-detect-interface-tun-routing.md)
- [sing-box store_dns 怎么配置？持久化 DNS 缓存字段排查教程](docs/tutorials/sing-box-store-dns-dns-cache-config.md)
- [sing-box dns.rules[*].rule_set 不生效怎么办？DNS 规则匹配与 final 排查教程](docs/tutorials/sing-box-dns-rules-rule-set-not-working.md)
- [sing-box route.rule_set 怎么配置？规则集引用与路由匹配排查教程](docs/tutorials/sing-box-route-rule-set-config.md)
- [sing-box check 怎么判断配置检查成功？用退出状态排查 JSON 配置](docs/tutorials/sing-box-check-exit-status-json-config.md)
- [sing-box rule_set 配置报错排查：source 规则集格式与 DNS 引用位置](docs/tutorials/sing-box-rule-set-source-format-troubleshooting.md)
- [Clash Verge Rev 7890 端口被占用怎么办？Windows/macOS 排查教程](docs/tutorials/clash-verge-rev-7890-port-occupied-windows-macos.md)
- [边界云流量加油包购买与到账教程：季付、年付和按量订阅怎么加流量](docs/tutorials/bianjiecloud-traffic-topup-guide.md)
- [海外 Apple ID 下载 Shadowrocket：iPhone 安全安装与账号切换指南](docs/tutorials/overseas-apple-id-download-shadowrocket-iphone.md)
- [CMFA 安卓订阅导入与自动更新教程](docs/tutorials/cmfa-android-subscription-import-guide.md)
- [iPhone Shadowrocket（小火箭）导入订阅与连接教程](docs/tutorials/iphone-shadowrocket-subscription-setup.md)
- [Mac 安装边界云官方客户端：Apple 芯片与 Intel 版选择指南](docs/tutorials/macos-official-client-apple-silicon-intel-installation.md)
- [Clash Verge Rev 订阅导入与系统代理配置：Windows / macOS 完整步骤](docs/tutorials/clash-verge-rev-subscription-import-windows-macos.md)
- [Android 官方客户端安装与连接：边界云安卓 App 使用教程](docs/tutorials/android-official-client-install-connect-guide.md)
- [一文看懂智能分流和全局代理：规则、全局、直连与 TUN 模式](docs/tutorials/intelligent-split-global-proxy-tun-mode.md)
- [2026 年 10 月边界云新手指南：注册、套餐与第一次连接](docs/tutorials/bianjiecloud-getting-started-guide.md)
- [订阅链接怎么选与泄露处理：clash_meta、v2rayn、singbox 教程（2026 年 10 月）](docs/tutorials/subscription-link-format-and-leak-handling.md)
- [2026 年 10 月边界云套餐怎么选：季付、年付与按量流量包对比](docs/tutorials/bianjiecloud-plans-guide.md)
- [代理线路怎么选：Clash Verge Rev 测速、地区与用途判断](docs/tutorials/choose-proxy-line-clash-verge-rev.md)
- [边界云账号安全实操：密码、两步验证与订阅链接保护](docs/tutorials/account-security-password-2fa-subscription-link.md)
- [sing-box 1.14+ hijack-dns 规则验证与最小修复教程](docs/tutorials/sing-box-1-14-hijack-dns-rule-verification.md)
- [Clash Verge Rev 订阅导入失败（client error Connect）排查教程](docs/tutorials/clash-verge-rev-subscription-client-error-connect-troublesho.md)

## 工具

- [Windows tracert 出现 Request timed out 怎么办？路由诊断与代理判断](docs/tools/windows-tracert-request-timed-out-route-diagnosis.md)
- [Windows PowerShell curl 参数报错怎么办？curl.exe 代理诊断与命令排查](docs/tools/windows-powershell-curl-parameter-error-curl-exe-proxy-diagn.md)
- [curl 应用层代理诊断：Windows PowerShell 与 macOS 如何确认 Clash 是否生效](docs/tools/curl-application-proxy-diagnostics-windows-macos-clash.md)
- [2026 年 10 月边界云线路测速报告：53 条线路晚高峰延迟、速度与解锁实测](docs/tools/2026-10-bianjiecloud-line-benchmark.md)

## 常见问题

- [套餐到期、流量不足如何处理：加油包与订阅切换指南](docs/faq/renew-or-add-traffic-subscription-guide.md)
- [套餐流量什么时候重置？按量流量包是否清零的判断与处理](docs/faq/traffic-reset-and-data-package-expiration.md)
- [边界云付款方式与 USDT TRC20 支付排查指南](docs/faq/payment-methods-usdt-trc20-troubleshooting.md)
- [2026 年 10 月订阅导入失败排查：Clash Verge Rev、CMFA、Shadowrocket 更新失败怎么办](docs/faq/subscription-import-update-failed-troubleshooting.md)
- [2026 年 10 月 ChatGPT、Claude、Gemini 打不开怎么办：AI 工具访问排查](docs/faq/ai-tools-access-troubleshooting.md)
- [2026 年 10 月边界云连不上怎么办？节点超时、网页打不开与速度慢排查](docs/faq/bianjie-cloud-cannot-connect-troubleshooting.md)

## 关于 边界云加速

边界云加速 官网：https://www.bianjiehub.com/
