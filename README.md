# Loon 分流规则

用于在新设备上恢复分流逻辑。无代理节点、私人订阅、插件、证书或密钥。需要自行添加节点。

## 换 iPhone

1. 在 Loon 的远程配置导入中粘贴下方链接，保存为一份新配置。保留原配置以便切回。
2. 切换前确认已添加自己的节点订阅。选择规则模式，更新规则资源。广告分流应选择 REJECT。
3. 检查日本、美国、新加坡各组成员。自动组根据名称筛选，节点名称需要包含地区标记，新加坡低倍率还要求低倍率标记。若组为空，请在本机调整筛选条件。

**建议使用 [分组订阅版](https://raw.githubusercontent.com/fwbw2333/loon-rules/main/Loon-Sync.lcf)**

```text
https://raw.githubusercontent.com/fwbw2333/loon-rules/main/Loon-Sync.lcf
```

这份配置引用 10 份分类列表及 17 个第三方规则源。分类列表在仓库更新后，可在 Loon 里刷新规则。手机上的修改不会自动写回仓库。策略组、筛选器等结构变更需要重新导入或手动调整。部分客户端重新下载整份配置时会覆盖本地修改，请另外保存自己的节点订阅。

**备选 [内嵌版](https://raw.githubusercontent.com/fwbw2333/loon-rules/main/Loon.lcf)**

包含 15,974 条内嵌规则和同一批 17 个上游订阅。适合首次导入或分类链接下载不稳定时使用。内嵌条目随配置文件更新。两版任选一份，不要重复添加。内嵌版的本地规则和分组版的远程规则优先级可能不同。

## 只订阅某个分类

将下表中的链接复制到规则订阅，指定对应策略。单独订阅广告补充时，仍建议保留 [anti-AD](https://raw.githubusercontent.com/privacy-protection-tools/anti-AD/master/anti-ad-surge.txt) 和 [AWAvenue](https://raw.githubusercontent.com/TG-Twilight/AWAvenue-Ads-Rule/main/Filters/AWAvenue-Ads-Rule-Loon.module) 两个主库。

| 分类文件 | 策略 | 条目数 |
|---|---|---:|
| [ads.list](https://raw.githubusercontent.com/fwbw2333/loon-rules/main/ads.list) | REJECT | 1,276 |
| [speed.list](https://raw.githubusercontent.com/fwbw2333/loon-rules/main/speed.list) | 国际测速 | 7 |
| [ai.list](https://raw.githubusercontent.com/fwbw2333/loon-rules/main/ai.list) | AI 服务 | 77 |
| [dev.list](https://raw.githubusercontent.com/fwbw2333/loon-rules/main/dev.list) | 开发服务 | 17 |
| [sg.list](https://raw.githubusercontent.com/fwbw2333/loon-rules/main/sg.list) | 新加坡低倍率 | 8 |
| [media.list](https://raw.githubusercontent.com/fwbw2333/loon-rules/main/media.list) | 影音媒体 | 578 |
| [social.list](https://raw.githubusercontent.com/fwbw2333/loon-rules/main/social.list) | 社交通讯 | 627 |
| [google.list](https://raw.githubusercontent.com/fwbw2333/loon-rules/main/google.list) | Google 服务 | 42 |
| [proxy.list](https://raw.githubusercontent.com/fwbw2333/loon-rules/main/proxy.list) | 日常分流 | 6,278 |
| [direct.list](https://raw.githubusercontent.com/fwbw2333/loon-rules/main/direct.list) | DIRECT | 7,064 |

## 换用 Mihomo

[动态规则片段](https://raw.githubusercontent.com/fwbw2333/loon-rules/main/rule-providers.yaml) 使用 classical / text，包含上表 10 个分类。[静态规则片段](https://raw.githubusercontent.com/fwbw2333/loon-rules/main/local-rules.yaml) 直接列出同一批规则。二选一，合并到已有配置，将策略名换成客户端中已有的策略组名，放在最终 MATCH 之前。以上片段不含节点和完整的 Loon 上游库，请勿作为机场订阅导入。其他软件请先核对规则格式。

## 来源和范围

上游包括 [anti-AD](https://github.com/privacy-protection-tools/anti-AD)、[AWAvenue](https://github.com/TG-Twilight/AWAvenue-Ads-Rule)、[blackmatrix7](https://github.com/blackmatrix7/ios_rule_script)、[可莉](https://kelee.one/)、[QuixoticHeart](https://github.com/QuixoticHeart/rule-set)，图标来自 [Orz-3](https://github.com/Orz-3/mini)。分类列表是去重后的补充规则。上游内容由各自维护者提供，使用和再分发时请遵守各自授权。

本仓库仅用于规则和策略迁移。不会恢复 App 插件参数、MitM 设置、节点凭据或历史记录。请勿提交自己的完整配置、订阅地址或截图中的密钥。
