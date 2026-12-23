# Surge 规则集

集中维护常用的 Surge 分流规则与模块，优先使用范围明确的域名匹配，避免误伤其他服务。

## iCloud 备份直连

- [模块链接](https://raw.githubusercontent.com/fffllight/surge-rules/main/modules/icloud-backup-direct.sgmodule)：在 Surge 的模块页面通过 URL 安装并启用。
- [规则集链接](https://raw.githubusercontent.com/fffllight/surge-rules/main/rules/icloud-backup-direct.list)：也可以在配置的 `[Rule]` 中手动添加以下一行，放在其他代理规则之前。

```ini
RULE-SET,https://raw.githubusercontent.com/fffllight/surge-rules/main/rules/icloud-backup-direct.list,DIRECT
```

两种方式任选其一。模块会在主配置规则之前注入直连规则；如有其他模块冲突，请检查实际匹配顺序。

规则仅针对 iCloud 内容域名和两个存储端点。AWS、Google 端点也可能被其他服务共用，匹配它们的所有请求均会直连。启用后请在 Surge 请求详情中确认实际出口为 DIRECT，不需要将整个 AWS 或 Google 域名直连。

## Tailscale 网段直达

- [模块链接](https://raw.githubusercontent.com/fffllight/surge-rules/main/modules/tailscale-tailnet.sgmodule)：在 Surge 的模块页面通过 URL 安装并启用。
- [规则集链接](https://raw.githubusercontent.com/fffllight/surge-rules/main/rules/tailscale-tailnet.list)：也可以在配置的 `[Rule]` 中手动添加以下一行，放在其他代理规则之前。

```ini
RULE-SET,https://raw.githubusercontent.com/fffllight/surge-rules/main/rules/tailscale-tailnet.list,Tailscale
```

Surge 里的 Tailscale 是策略而非系统 VPN：浏览器访问 tailnet 节点 IP（100.64.0.0/10）时，必须有规则把流量交给 Tailscale 策略，否则会被当作普通直连从物理网卡发出，请求记录里也不会出现。本规则覆盖 IPv4 的 100.64.0.0/10 与 tailnet 的 IPv6 网段 fd7a:115c:a1e0::/48；策略名按本机配置里的 Tailscale 策略名填写，此处为 `Tailscale`。

## 目录

- `rules/`：可订阅的规则集。
- `modules/`：可直接安装的 Surge 模块。

不保存节点、订阅凭据或完整个人配置。
