# my-rules · Mihomo 专用规则

本仓库只输出 Mihomo 可直接使用的 YAML 规则集（`behavior: classical`、`format: yaml`）。GitHub Actions 每日北京时间 10:17 同步上游；所有规则先下载、校验，再统一写入，任一来源失败或规则数量低于阈值时，本轮更新失败并保留上一版。

## 订阅地址

| 规则 | 上游来源 | 文件 |
| --- | --- | --- |
| LAN | ACL4SSR | [LAN.yaml](https://raw.githubusercontent.com/jarod360/my-rules/main/rules/LAN.yaml) |
| ESET_China | 本地维护 | [ESET_China.yaml](https://raw.githubusercontent.com/jarod360/my-rules/main/rules/ESET_China.yaml) |
| AI | ACL4SSR + MetaCubeX | [AI.yaml](https://raw.githubusercontent.com/jarod360/my-rules/main/rules/AI.yaml) |
| MuseAI | VPSDance + 本地补充 | [MuseAI.yaml](https://raw.githubusercontent.com/jarod360/my-rules/main/rules/MuseAI.yaml) |
| YouTube | ACL4SSR | [YouTube.yaml](https://raw.githubusercontent.com/jarod360/my-rules/main/rules/YouTube.yaml) |
| TikTok | ACL4SSR | [TikTok.yaml](https://raw.githubusercontent.com/jarod360/my-rules/main/rules/TikTok.yaml) |
| Netflix | ACL4SSR | [Netflix.yaml](https://raw.githubusercontent.com/jarod360/my-rules/main/rules/Netflix.yaml) |
| Game | ACL4SSR 多游戏平台规则合并 | [Game.yaml](https://raw.githubusercontent.com/jarod360/my-rules/main/rules/Game.yaml) |
| Google | ACL4SSR | [Google.yaml](https://raw.githubusercontent.com/jarod360/my-rules/main/rules/Google.yaml) |
| AppleID | 本地维护的 Apple ID 认证域名 | [AppleID.yaml](https://raw.githubusercontent.com/jarod360/my-rules/main/rules/AppleID.yaml) |
| Apple | ACL4SSR + SukkaW | [Apple.yaml](https://raw.githubusercontent.com/jarod360/my-rules/main/rules/Apple.yaml) |
| Telegram | ACL4SSR + SukkaW | [Telegram.yaml](https://raw.githubusercontent.com/jarod360/my-rules/main/rules/Telegram.yaml) |
| SpeedtestIntl | SukkaW Ruleset | [SpeedtestIntl.yaml](https://raw.githubusercontent.com/jarod360/my-rules/main/rules/SpeedtestIntl.yaml) |
| Direct | ACL4SSR 中国域名 + 常用直连站点 | [Direct.yaml](https://raw.githubusercontent.com/jarod360/my-rules/main/rules/Direct.yaml) |
| Proxy | ACL4SSR GFWList + Lite + Media | [Proxy.yaml](https://raw.githubusercontent.com/jarod360/my-rules/main/rules/Proxy.yaml) |

完整接入示例：[examples/rule-providers.yaml](examples/rule-providers.yaml)。只合并 rule-providers 和 rules，不要覆盖机场节点及现有策略组。示例中的策略组名称需与实际配置一致。AppleID 在 Apple 前；AI/MuseAI、YouTube 在 Google 前；业务规则在 Direct/Proxy 前。

## 来源选择与边界

- [ACL4SSR/ACL4SSR](https://github.com/ACL4SSR/ACL4SSR)：本仓库的主要业务规则来源。其 Clash 原生规则列表覆盖 AI、Apple、Netflix、Telegram、TikTok、YouTube、Google、多个游戏平台、GFWList、中国域名和局域网；上游自动更新记录可核查。项目采用 CC BY-SA 4.0，保留来源与许可说明。
- [SukkaW/Surge](https://github.com/SukkaW/Surge)：SpeedtestIntl 使用其 Mihomo 专用测速域名集。上游提供自动收集的测速服务器域名；本仓库排除 `fast.com`，避免与 Netflix 分流冲突。项目采用 AGPL-3.0。
- [MetaCubeX/meta-rules-dat](https://github.com/MetaCubeX/meta-rules-dat)：仅补充 AI 域名集；与 ACL4SSR AI 规则合并后去重。
- [VPSDance/ai-proxy-rules](https://github.com/VPSDance/ai-proxy-rules)：MuseAI 单独维护，避免把普通 Meta 服务全部归入 AI。
- AppleID 是少量明确的认证域名，单独维护；ACL4SSR 的 Apple 规则负责 Apple 通用服务。
- Kelee/Loon 规则暂不作为自动源：它的下载端存在客户端识别限制，当前没有验证出可稳定、可公开复现的 Mihomo 规则源。不会把未经验证的 Loon 内容当作 Mihomo 规则。
- Game 是多个游戏平台规则的并集，不把 SteamCN 等中国区直连规则混入代理游戏集。
- Direct 与 Proxy 是 ACL4SSR 多个分类合并后的通用规则，不保证与已删除的旧规则逐条等价。规则顺序仍决定最终分流结果。

## 更新与校验

- 规则源及最低规则数量阈值见 [sources.json](sources.json)。
- 生成器：[scripts/update.py](scripts/update.py)。
- 每次同步检查下载状态、UTF-8、规则类型、CIDR 格式、空规则集及最低数量；所有规则集全部通过后才写入。
- 上游没有变化时不会产生无意义提交。
- 规则更新失败时不会覆盖仓库中上一版有效规则。

## 许可

上游规则按各自项目许可使用并保留归属信息：ACL4SSR（CC BY-SA 4.0）、SukkaW/Surge（AGPL-3.0，文本见 [LICENSES/SukkaW-AGPL-3.0.txt](LICENSES/SukkaW-AGPL-3.0.txt)）、MetaCubeX（GPL-3.0）、VPSDance（MIT）。详情以各上游仓库当前许可文件为准。
