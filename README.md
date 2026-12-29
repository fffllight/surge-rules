# Surge 规则集

集中维护常用的 Surge 分流规则与模块，优先使用范围明确的域名匹配，避免误伤其他服务。

## MESL 地区策略组（Surge 关联配置）

先复制一份关联配置试用。在副本中仅替换 `[Proxy Group]` 下原本的 `#!include MESL.conf`，不要追加第二份策略组。保留 `[Proxy]` 中的 MESL 引用和本地 Tailscale 策略，保留 `[Rule]` 引用。

```ini
[Proxy Group]
#!include https://raw.githubusercontent.com/fffllight/surge-rules/main/groups/CyanGroup.conf
```

如果当前版本不接受远程引用，直接用 [策略组文件](https://raw.githubusercontent.com/fffllight/surge-rules/main/groups/CyanGroup.conf) 的内容替换整个 `[Proxy Group]` 段。粘贴版仍会随订阅更新节点，但不跟随仓库更新组定义。

`Proxy` → `🌐 地区选择` → 地区组 → 节点。业务组选择 `Proxy` 跟随全局出口，或单独指定地区。地区组手动选择；家宽和低倍率按节点名额外筛选。Auto 和 Fallback 跨地区，固定出口时不要选。首次启用前检查各组选择。

业务组名来自本机 MESL Clash 订阅，主组映射为 Surge 的 `Proxy`。如手机规则引用了不同名称，请保留原配置并核对缺失组。回滚时切回原配置即可。

## 一次安装全部规则

在 Surge → 模块 → 通过 URL 安装，粘贴 [Cyan 综合分流](https://raw.githubusercontent.com/fffllight/surge-rules/main/modules/cyan.sgmodule) 的链接。启用前确认当前配置已有 `Tailscale`、`🤖 AI` 和 `Proxy` 策略。综合模块包含下方三个模块的规则，请勿重复启用。没有 Tailscale 策略时，可单独安装需要的模块。

## Meta 与 AppleFlow 分流

在 Surge 的模块页面通过 URL 安装并启用[分流模块](https://raw.githubusercontent.com/fffllight/surge-rules/main/modules/meta-appleflow.sgmodule)。主配置需有 `🤖 AI` 和 `Proxy` 两个同名策略。模块直接引用 Bojin 和 [AppleFlow](https://github.com/Kianuni/AppleFlow) 的上游规则集。

- Meta、Apple AI 扩展 → `🤖 AI`
- Apple PCC → `Proxy`
- APNs、中文 Siri → `DIRECT`，并为 Siri 追加 6 项真实 IP 匹配。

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
