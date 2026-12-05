# my-rules · Mihomo 专用规则

每日北京时间 10:17（UTC 02:17）自动同步。规则均为 `behavior: classical`、`format: yaml`，更新间隔建议 86400 秒。所有源通过公开 GitHub Raw 获取；下载失败、空文件、非法格式或规则数量异常下降时，整次更新失败，保留上次有效版本。

## 订阅地址

| 规则 | 来源 | 文件 |
| --- | --- | --- |
| LAN | blackmatrix7/ios_rule_script | [LAN.yaml](https://raw.githubusercontent.com/jarod360/my-rules/main/rules/LAN.yaml) |
| ESET_China | ESET KB332（本地维护） | [ESET_China.yaml](https://raw.githubusercontent.com/jarod360/my-rules/main/rules/ESET_China.yaml) |
| AI | MetaCubeX/meta-rules-dat | [AI.yaml](https://raw.githubusercontent.com/jarod360/my-rules/main/rules/AI.yaml) |
| MuseAI | VPSDance/ai-proxy-rules + 本地补充 | [MuseAI.yaml](https://raw.githubusercontent.com/jarod360/my-rules/main/rules/MuseAI.yaml) |
| YouTube | blackmatrix7/ios_rule_script | [YouTube.yaml](https://raw.githubusercontent.com/jarod360/my-rules/main/rules/YouTube.yaml) |
| TikTok | blackmatrix7/ios_rule_script | [TikTok.yaml](https://raw.githubusercontent.com/jarod360/my-rules/main/rules/TikTok.yaml) |
| Netflix | blackmatrix7/ios_rule_script | [Netflix.yaml](https://raw.githubusercontent.com/jarod360/my-rules/main/rules/Netflix.yaml) |
| Game | blackmatrix7/ios_rule_script | [Game.yaml](https://raw.githubusercontent.com/jarod360/my-rules/main/rules/Game.yaml) |
| Google | blackmatrix7/ios_rule_script | [Google.yaml](https://raw.githubusercontent.com/jarod360/my-rules/main/rules/Google.yaml) |
| AppleID | blackmatrix7/ios_rule_script | [AppleID.yaml](https://raw.githubusercontent.com/jarod360/my-rules/main/rules/AppleID.yaml) |
| Apple | blackmatrix7/ios_rule_script | [Apple.yaml](https://raw.githubusercontent.com/jarod360/my-rules/main/rules/Apple.yaml) |
| Telegram | blackmatrix7/ios_rule_script | [Telegram.yaml](https://raw.githubusercontent.com/jarod360/my-rules/main/rules/Telegram.yaml) |
| SpeedtestIntl | blackmatrix7/ios_rule_script | [SpeedtestIntl.yaml](https://raw.githubusercontent.com/jarod360/my-rules/main/rules/SpeedtestIntl.yaml) |
| Direct | blackmatrix7/ios_rule_script | [Direct.yaml](https://raw.githubusercontent.com/jarod360/my-rules/main/rules/Direct.yaml) |
| Proxy | blackmatrix7/ios_rule_script | [Proxy.yaml](https://raw.githubusercontent.com/jarod360/my-rules/main/rules/Proxy.yaml) |

完整接入示例：[examples/rule-providers.yaml](examples/rule-providers.yaml)。将示例中的 provider 与 rules 合并到现有配置，不要覆盖机场节点或策略组。AppleID 必须在 Apple 前，AI/MuseAI 在 Google 前，YouTube 在 Google 前，具体业务规则在 Direct/Proxy 前。Apple、Telegram 策略组需存在，或改为现有策略组名。

## 来源与边界

- [blackmatrix7/ios_rule_script](https://github.com/blackmatrix7/ios_rule_script)：GPL-2.0，保留许可。
- [MetaCubeX/meta-rules-dat](https://github.com/MetaCubeX/meta-rules-dat)：GPL-3.0，AI 使用 category-ai-!cn 域名集并转换为 classical。
- [VPSDance/ai-proxy-rules](https://github.com/VPSDance/ai-proxy-rules)：MIT，MuseAI 保持独立，避免把所有 Meta 社交服务强制归入 AI。
- [ESET KB332](https://support.eset.com/cn/kb332-cn)：ESET_China 是保守的本地中国更新服务规则，不代表原 Kelee 全量规则。
- SpeedtestIntl 是已知测速平台域名集合，排除通用 speedtest 关键词与 Netflix 的 fast.com；不能精确区分每个测试服务器的位置。
- Kelee/Loon 下载和规则更新时间尚未验证，不依赖受客户端限制的接口；待确认可用来源和授权后再考虑接入。
- Direct/Proxy 为所列上游规则，并非 Kelee 的逐条等价替代。每日同步不代表上游每天修改。

规则生成配置见 [sources.json](sources.json)，许可见 [LICENSES](LICENSES)。生成脚本可本地运行：`python3 scripts/update.py`。

