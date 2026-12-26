# Loon 自用分流规则

个人自用，按自己的网络环境和使用习惯整理，方便在不同设备间同步分流规则。按需更新，不保证适用于其他网络环境。

本仓库只提供规则和策略配置，不提供代理节点、节点订阅或账号凭据，也不包含插件、脚本和证书。

## 引用与致谢

两份 Loon 配置都直接引用以下 **17 个外部规则文件**。点击文件名可查看配置中使用的原始地址。感谢各项目作者和维护者。

| 来源 | 引用文件 | 对应策略 |
| --- | --- | --- |
| [privacy-protection-tools / anti-AD](https://github.com/privacy-protection-tools/anti-AD) | [anti-ad-surge.txt](https://raw.githubusercontent.com/privacy-protection-tools/anti-AD/master/anti-ad-surge.txt) | 广告分流 |
| [TG-Twilight / AWAvenue-Ads-Rule](https://github.com/TG-Twilight/AWAvenue-Ads-Rule) | [AWAvenue-Ads-Rule-Loon.module](https://raw.githubusercontent.com/TG-Twilight/AWAvenue-Ads-Rule/main/Filters/AWAvenue-Ads-Rule-Loon.module) | 广告分流 |
| [可莉 / Kelee](https://kelee.one/) | [AI.lsr](https://kelee.one/Tool/Loon/Lsr/AI.lsr) | AI 服务 |
| [可莉 / Kelee](https://kelee.one/) | [Telegram.lsr](https://rule.kelee.one/Loon/Telegram.lsr) | 社交通讯 |
| [可莉 / Kelee](https://kelee.one/) | [TikTok.lsr](https://kelee.one/Tool/Loon/Lsr/TikTok.lsr) | 新加坡低倍率 |
| [可莉 / Kelee](https://kelee.one/) | [REGION_SPLITTER.lsr](https://kelee.one/Tool/Loon/Lsr/REGION_SPLITTER.lsr)、[LAN_SPLITTER.lsr](https://kelee.one/Tool/Loon/Lsr/LAN_SPLITTER.lsr) | DIRECT |
| [blackmatrix7 / ios_rule_script](https://github.com/blackmatrix7/ios_rule_script) | [YouTube.list](https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Loon/YouTube/YouTube.list)、[Spotify.list](https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Loon/Spotify/Spotify.list) | 影音媒体 |
| [blackmatrix7 / ios_rule_script](https://github.com/blackmatrix7/ios_rule_script) | [GitHub.list](https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Loon/GitHub/GitHub.list) | 开发服务 |
| [blackmatrix7 / ios_rule_script](https://github.com/blackmatrix7/ios_rule_script) | [Discord.list](https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Loon/Discord/Discord.list)、[Twitter.list](https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Loon/Twitter/Twitter.list) | 社交通讯 |
| [blackmatrix7 / ios_rule_script](https://github.com/blackmatrix7/ios_rule_script) | [Google.list](https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Loon/Google/Google.list) | Google 服务 |
| [blackmatrix7 / ios_rule_script](https://github.com/blackmatrix7/ios_rule_script) | [BiliBili.list](https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Loon/BiliBili/BiliBili.list)、[Steam.list](https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Loon/Steam/Steam.list)、[Microsoft.list](https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Loon/Microsoft/Microsoft.list) | DIRECT |
| [QuixoticHeart / rule-set](https://github.com/QuixoticHeart/rule-set) | [cn.list](https://raw.githubusercontent.com/QuixoticHeart/rule-set/refs/heads/ruleset/loon/cn.list) | DIRECT |

- **策略图标**来自 [Orz-3 / mini · Color](https://github.com/Orz-3/mini/tree/master/Color)。
- **本仓库的补充规则**由既有 Loon 规则和桌面端 Bowel / Mihomo 分流规则合并、筛选、去重后整理而成。整理时参考了 [blackmatrix7 的 Privacy 规则](https://github.com/blackmatrix7/ios_rule_script/tree/master/rule/Loon/Privacy) 和本地 GeoSite 分类数据。部分历史条目没有保留逐条出处。
- 第三方规则和图标的权利归各自权利人所有。引用、修改或再分发前，请查阅对应项目的许可和使用说明。若有署名遗漏或需移除的内容，可通过 [Issues](https://github.com/fwbw2333/loon-rules/issues) 联系。

## Loon 配置

| 文件 | 更新方式 |
| --- | --- |
| [Loon-Sync.lcf](https://raw.githubusercontent.com/fwbw2333/loon-rules/main/Loon-Sync.lcf) | 分组订阅版。引用本仓库的 10 份分类列表和上表的 17 个外部文件。在 Loon 内刷新规则即可获取列表更新。 |
| [Loon.lcf](https://raw.githubusercontent.com/fwbw2333/loon-rules/main/Loon.lcf) | 内嵌版。10 个分类的规则写在配置内，仍需联网更新上表的 17 个外部文件。 |

<details>
<summary>导入与策略说明</summary>

在 Loon 中将其中一份配置的原始链接导入为新配置，保留原配置以便切回。添加自己的节点订阅，更新规则，检查各策略组是否有可用成员。两版规则的匹配顺序可能不同。

- 日本、美国和新加坡组按节点名称筛选。新加坡组还要求低倍率标记。组为空时需调整筛选条件。
- `FINAL` 处理前面规则都未命中的请求。按默认选择，后备策略依次尝试日本、美国和新加坡组。所有候选都不可用时，连接仍会失败。
- 广告分流默认选择 `REJECT`。配置启用了 STUN 拦截，部分音视频通话可能受影响。
- 刷新列表不会更新策略组和筛选器。重新导入整份配置前请备份本地修改，设备上的修改不会自动同步回仓库。

</details>

## 分类规则

共 10 个分类，合计 15,974 条补充规则。下表链接可单独订阅，已使用整份配置时无需重复添加。`ads.list` 仅作补充，完整配置还引用了 anti-AD 和 AWAvenue。

| 分类文件 | 策略 | 条目数 |
|---|---|---:|
| [ads.list](https://raw.githubusercontent.com/fwbw2333/loon-rules/main/ads.list) | 广告分流（默认 REJECT） | 1,276 |
| [speed.list](https://raw.githubusercontent.com/fwbw2333/loon-rules/main/speed.list) | 国际测速 | 7 |
| [ai.list](https://raw.githubusercontent.com/fwbw2333/loon-rules/main/ai.list) | AI 服务 | 77 |
| [dev.list](https://raw.githubusercontent.com/fwbw2333/loon-rules/main/dev.list) | 开发服务 | 17 |
| [sg.list](https://raw.githubusercontent.com/fwbw2333/loon-rules/main/sg.list) | 新加坡低倍率 | 8 |
| [media.list](https://raw.githubusercontent.com/fwbw2333/loon-rules/main/media.list) | 影音媒体 | 578 |
| [social.list](https://raw.githubusercontent.com/fwbw2333/loon-rules/main/social.list) | 社交通讯 | 627 |
| [google.list](https://raw.githubusercontent.com/fwbw2333/loon-rules/main/google.list) | Google 服务 | 42 |
| [proxy.list](https://raw.githubusercontent.com/fwbw2333/loon-rules/main/proxy.list) | 日常分流 | 6,278 |
| [direct.list](https://raw.githubusercontent.com/fwbw2333/loon-rules/main/direct.list) | DIRECT | 7,064 |

## Mihomo 规则片段

[rule-providers.yaml](https://raw.githubusercontent.com/fwbw2333/loon-rules/main/rule-providers.yaml) 远程引用上述 10 份分类列表，[local-rules.yaml](https://raw.githubusercontent.com/fwbw2333/loon-rules/main/local-rules.yaml) 将相同条目写入本地。两者均为规则片段，未包含上表的 17 个外部规则文件。

合并到现有配置时任选一份，将策略名对应到已有策略组，并将分流规则放在最终的 `MATCH` 之前。
