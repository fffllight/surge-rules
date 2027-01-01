# Surge 规则集

为 iOS Surge 的 MESL 订阅提供地区策略组、Tailscale 分流、iCloud 备份直连和 Meta / AppleFlow 规则。节点与基础规则由 MESL 提供，个人设置留在本地关联配置中。仓库不保存节点、订阅凭据或完整个人配置。

| 需要的功能 | 使用方式 |
| --- | --- |
| 按地区选节点 | 在关联配置的 `[Proxy Group]` 中引用 [CyanGroup.conf](groups/CyanGroup.conf) |
| 全部分流规则 | 安装 [Cyan 综合分流](https://raw.githubusercontent.com/fffllight/surge-rules/main/modules/cyan.sgmodule)，需要 `Tailscale`、`🤖 AI`、`Proxy` |
| 只用部分规则 | 按需安装下方独立模块，不与综合模块同时启用 |

## 配置 MESL 地区分组

在 Surge 中保留原订阅，新建或复制一份关联配置。以下示例假设原订阅文件名为 `MESL.conf`，文件名不同请替换两处本地引用。只修改对应段，保留其余个人设置。

```ini
[Proxy]
#!include MESL.conf

[Proxy Group]
#!include https://raw.githubusercontent.com/fffllight/surge-rules/main/groups/CyanGroup.conf

[Rule]
#!include MESL.conf
```

`[Proxy Group]` 只引用 CyanGroup，替换该段原有的 MESL 引用。策略组使用关联配置，因为 Surge 模块不能定义 `[Proxy Group]`。已有本地 `Tailscale` 策略时，保留它和对应的登录配置。

### 选择出口

[CyanGroup.conf](groups/CyanGroup.conf) 定义了 48 个策略组，其中 14 个地区组按节点名筛选。`🏠 家宽节点` 和 `💰 低倍率节点` 是额外筛选，同一节点可以同时出现在地区组和这些组中。

- **固定地区**：在 `Proxy` 中选 `🌐 地区选择`，再选地区组和具体节点。例如 `Proxy` → `🌐 地区选择` → `🇸🇬 新加坡组` → 指定节点。
- **按业务分流**：业务组选择 `Proxy` 时跟随主出口，也可从该组提供的选项中单独指定地区。
- **自动选择**：`Auto` 按测速结果选节点，`Fallback` 按可用性切换。两者都可能跨地区，均排除本地 `Tailscale` 策略。

策略组名按 MESL 的 **iOS Surge** 规则对齐。保存时若提示找不到策略，请逐字核对规则目标与组名，包括图标、大小写和繁简体。

## 安装分流模块

在 **Surge → 模块 → 通过 URL 安装** 中粘贴模块链接并启用。已安装综合模块时，关闭下表中的独立模块。没有使用 Tailscale 时，可只安装前两项。

| 独立模块（复制链接） | 规则目标 | 需要已有的策略 |
| --- | --- | --- |
| [iCloud 备份直连](https://raw.githubusercontent.com/fffllight/surge-rules/main/modules/icloud-backup-direct.sgmodule) | iCloud 内容域名与两个存储端点 → `DIRECT` | 无 |
| [Meta 与 AppleFlow](https://raw.githubusercontent.com/fffllight/surge-rules/main/modules/meta-appleflow.sgmodule) | Meta、Apple AI 扩展 → `🤖 AI`；PCC → `Proxy`；APNs、中文 Siri → `DIRECT` | `🤖 AI`、`Proxy` |
| [Tailscale 网段直达](https://raw.githubusercontent.com/fffllight/surge-rules/main/modules/tailscale-tailnet.sgmodule) | Tailnet IPv4 / IPv6 → `Tailscale`，并覆写 MESL 的两项绕过列表 | `Tailscale` |

Meta 与 AppleFlow 模块引用 [Bojin Meta](https://surge.bojin.co/geosite/strict/meta) 和 [AppleFlow](https://github.com/Kianuni/AppleFlow) 上游规则，并为 Siri 追加 6 项 `always-real-ip` 匹配。[iCloud 规则集](rules/icloud-backup-direct.list) 中的 AWS 和 Google 存储端点可能由多个服务共用，所有匹配请求都会直连。

## 启用 Surge 内置 Tailscale

在本地关联配置的 `[Proxy]` 段中，紧接 `#!include MESL.conf` 添加这一行：

```ini
Tailscale = tailscale, section-name=home
```

再单独添加登录段，保存后在 Surge 策略编辑器中完成交互登录：

```ini
[Tailscale home]
interactive-login = true
```

模块负责分流，登录身份留在设备上。[Tailnet 规则集](rules/tailscale-tailnet.list) 将 `100.64.0.0/10` 和 `fd7a:115c:a1e0::/48` 交给名为 `Tailscale` 的策略。

### 为什么需要覆写 MESL 的绕过列表？

MESL 原配置同时在 `skip-proxy` 和 `tun-excluded-routes` 中排除了 `100.64.0.0/10`。请求可能绕过系统代理和 Surge 虚拟网卡，根本进不了规则匹配。把分流规则移到最前面也解决不了这个问题。

**综合模块和 Tailscale 独立模块都会整项替换这两份列表。** 与制作模块时的 MESL 配置相比，两份列表各移除了 `100.64.0.0/10`，保留其他条目，不改 DNS。列表不会自动合并后续订阅或本地新增的排除项。使用其他订阅或自行调整过绕过列表时，请先对照[模块中的实际值](modules/tailscale-tailnet.sgmodule)。

### 验证连接

关闭 Wi-Fi，用蜂窝网络访问已知在线的 Tailnet 节点 IPv4 地址和服务端口，再查看 Surge 请求详情：

- **没有请求记录**：确认模块已更新并启用，检查生效配置的两份绕过列表是否仍排除了 `100.64.0.0/10`。
- **命中 `DIRECT` 或其他策略**：查看实际命中的规则，检查模块顺序和 Tailnet 规则集是否加载。
- **命中 `Tailscale` 仍不通**：检查交互登录状态、Tailnet 访问权限和目标服务监听端口。

## 手动引用规则集

自行维护 `[General]` 时，可按需将以下规则放在 `[Rule]` 中的基础规则之前。已启用对应模块时无需重复添加。

```ini
RULE-SET,https://raw.githubusercontent.com/fffllight/surge-rules/main/rules/icloud-backup-direct.list,DIRECT
RULE-SET,https://raw.githubusercontent.com/fffllight/surge-rules/main/rules/tailscale-tailnet.list,Tailscale
```

单独引用 `.list` 只添加匹配规则，不修改绕过列表。使用 MESL 和内置 Tailscale 时，需要自行从上述两项中移除 `100.64.0.0/10`。

## 更新与回滚

- **节点与基础规则**：更新原 `MESL.conf`。关联配置读取该文件的 `[Proxy]` 和 `[Rule]`。
- **策略组**：在 Surge 配置列表中更新关联配置。远程 `CyanGroup.conf` 首行自带 `#!MANAGED-CONFIG`，默认更新间隔为 24 小时，自动更新需要 Surge 主应用运行。旧副本提示缺少托管声明时，重新加载上方远程引用。不要把托管声明复制到本地主配置首行。
- **模块**：在 Surge 模块页面更新。只更新关联配置不会替换已安装的模块。
- **回滚**：禁用本次启用的模块，切回保留的原配置。

官方文档：[关联配置](https://manual.nssurge.com/profile/format.html) · [托管配置](https://manual.nssurge.com/profile/managed-profile.html) · [模块覆写](https://manual.nssurge.com/profile/module.html) · [Tailscale 策略](https://manual.nssurge.com/policies/tailscale.html)
