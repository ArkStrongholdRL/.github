![ArkStrongholdRL · 卫戍协议 · 策略研究与自动化](profile/assets/title.svg)

<p align="center">
  <a href="https://github.com/ArkStrongholdRL/ArkHarness/releases/latest"><img src="profile/assets/install.svg" alt="下载助手" height="38"></a>
  <a href="https://ark.harco.top/"><img src="profile/assets/guides.svg" alt="网页卫戍" height="38"></a>
  <a href="https://github.com/ArkStrongholdRL/ArkGuardRL-Core/blob/main/docs/usage.md"><img src="profile/assets/models.svg" alt="开发文档" height="38"></a>
  <a href="https://modelscope.cn/datasets/HarcoChen/Stronghold-Human-Trajectories"><img src="profile/assets/issues.svg" alt="申请数据" height="38"></a>
  <a href="https://qm.qq.com/q/UStKTtlhGa"><img src="profile/assets/qq.svg" alt="加入 QQ 群" height="38"></a>
</p>

**同一手牌，换个站位能守住吗？** 我们围绕《明日方舟》「卫戍协议：盟约」做自动对局和策略研究。用回放找到漏怪的那一刻，在模拟器里试几种摆法，再把选出的方案交给助手执行。

![01 自动对局](profile/assets/01.svg)

[**ArkHarness**](https://github.com/ArkStrongholdRL/ArkHarness) 用 MaaFramework 识别界面、执行操作。策略决定买谁、何时刷新和升级，布阵器再根据地图、敌人路线和干员技能选择站位与朝向。

- **跑一局**　[下载安装](https://github.com/ArkStrongholdRL/ArkHarness/releases/latest) · [使用指南](https://github.com/ArkStrongholdRL/ArkHarness/blob/main/docs/README.md) · 支持 AlphaArk 多指挥官策略和 Siracusa V23 铃兰 × 叙拉古专线。
- **写策略**　从[策略接口](https://github.com/ArkStrongholdRL/ArkHarness/blob/main/harness/adapters/contract.py)接入自己的决策逻辑，也可以通过 MCP 让智能体操作游戏。
- **识别商店**　[ShopRecognition](https://github.com/ArkStrongholdRL/ArkHarness-ShopRecognition) 的 [ONNX 模型](https://modelscope.cn/models/HarcoChen/ArkHarness-ShopRecognition) 区分 144 名干员、58 种物品和一个无法识别类别。低置信度时回退到 OCR。[静态资源库](https://github.com/ArkStrongholdRL/ArkHarness-static)维护图鉴和指挥官头像，内部截图集用于界面回归。

![02 网页卫戍](profile/assets/02.svg)

[**打开网页卫戍**](https://ark.harco.top/) 直接在浏览器里开单人局或联机。我们在 [Stronghold-Protocol 部署分支](https://github.com/ArkStrongholdRL/Stronghold-Protocol/tree/deploy/huawei) 加入了按内容版本缓存资源、按需下载音乐和按席位记录决策的功能。

想让智能体进房间？[**ark-play-core**](https://github.com/ArkStrongholdRL/ark-play-core) 通过网页服原生 WebSocket 协议接入，支持读取精简局面、批量操作和断线重连，提供 DSH 与 Codex MCP 入口。

![03 模拟与回放](profile/assets/03.svg)

[**ArkGuardRL-Core**](https://github.com/ArkStrongholdRL/ArkGuardRL-Core) 用 Rust 推演商店、盟约和战斗，通过 PyO3 提供 Python 接口。可以用 Gymnasium 训练策略，也可以载入同一个 R15 决策点，换一个隐藏首领再打。

| Core 在 Apple M5 上的项目基准 | 结果 |
| :--- | ---: |
| 完整模拟 14 回合，含战斗 | 52 局 / 秒 |
| 常规回合布阵 | 2.2 ms |
| 第 14 回合布阵 | 4.9 ms |

[环境用法](https://github.com/ArkStrongholdRL/ArkGuardRL-Core/blob/main/docs/usage.md) · [布阵接口](https://github.com/ArkStrongholdRL/ArkGuardRL-Core/blob/main/docs/placement.md) · [下载 Core](https://github.com/ArkStrongholdRL/ArkGuardRL-Core/releases/latest)

[**ArkGuardRL-Viewer**](https://github.com/ArkStrongholdRL/ArkGuardRL-Viewer) 把决策和战斗放回时间线上。先看购买前的商店和盟约，再看开战阵容，最后逐帧检查敌人从哪里漏过。

![04 策略研究](profile/assets/04.svg)

**固定指挥官和主盟约，单独训练能多赢多少局？** ArkGuardRL 先用行为克隆学习规则教师的经营决策，再用 PPO 微调。下层的 ark-layout 在阵容固定时搜索站位和朝向，并尝试把搜索结果蒸馏到轻量模型中。

![R15 通关率，维多利亚从 49.6% 到 83.1%，炎从 72.7% 到 80.4%，萨尔贡从 46.7% 到 64.6%，叙拉古从 38.5% 到 64.6%](profile/assets/results.svg)

单人规程 20 强化难度模拟评测中，在布阵器和评测种子都相同的三组里，**铃兰 × 叙拉古**提升最多，R15 通关率提高了 **26.1 个百分点**。图中带星号的维多利亚组同时把旧布阵器换成了 V2，无法单独估算专练的贡献。

<details>
<summary>查看四组专练对照和七条通用路线的完整数据</summary>

2026-12-30 · 单人规程 20 · **模拟器强化难度** · 无预演。评测种子未用于挑选模型。下表分别统计过 R14 和通关 R15，结果仅代表该模拟环境。

| 主盟约 × 指挥官 · 每组 480 局 | R14 基线 → 专练 | R15 基线 → 专练 |
| :--- | ---: | ---: |
| 维多利亚 × 变形者集群 | 83.3% → 93.5% | 49.6% → 83.1% |
| 炎 × 复奏 | 91.9% → 95.4% | 72.7% → 80.4% |
| 萨尔贡 × 娜仁图亚 | 87.1% → 90.8% | 46.7% → 64.6% |
| 叙拉古 × 铃兰 | 86.5% → 93.3% | 38.5% → 64.6% |

通用模型以 AlphaArk 为教师，轮换指挥官，统一使用 V2 布阵。指挥官分布与专练组不同，两表不能直接相减。

| 主盟约 · 每条路线 240 局 | 过 R14 | 通关 R15 |
| :--- | ---: | ---: |
| 莱塔尼亚 | 86.7% | 74.2% |
| 炎 | 89.2% | 59.2% |
| 谢拉格 | 85.0% | 50.8% |
| 维多利亚 | 85.8% | 48.8% |
| 萨尔贡 | 87.5% | 48.8% |
| 乌萨斯 | 80.8% | 40.8% |
| 叙拉古 | 78.3% | 31.2% |

</details>

![05 真人轨迹](profile/assets/05.svg)

[**Stronghold Human Trajectories**](https://modelscope.cn/datasets/HarcoChen/Stronghold-Human-Trajectories) 收录社区网页服的 **5,739 场对局**。每名玩家在一局中占一个席位，多人局可产生多条轨迹。首版共 7,118 条脱敏席位轨迹，保留决策前状态、实际动作和执行回执。

| 2027-01-01 | 单人席位 | 多人席位 | 可筛选的人工决策 |
| :--- | ---: | ---: | ---: |
| 完整局 · 保留胜负 | 1,384 | 1,979 | 735,124 |
| 中断补充集 · 无胜负标签 | 1,928 | 1,827 | 262,694 |
| **合计** | **3,312** | **3,806** | **997,818** |

用数据集内的 `reader.py` 读取样本。训练经营策略时可以利用中断前的有效动作，训练胜负预测时只用完整局。划分训练集与验证集时，同一局的所有席位应放在同一侧。

**下载须逐人申请、人工审批。** 仅限非商业研究与训练，禁止转发原始或逐局数据，禁止重识别。请在 ModelScope 说明研究目的、使用范围和保管方式。

---

感谢 [MaaFramework](https://github.com/MaaXYZ/MaaFramework)、[Stronghold-Protocol](https://github.com/sganggs/Stronghold-Protocol)、[AlphaArk](https://github.com/Archettto/alpha-ark) 和 [Siracusa AI](https://github.com/JayziLi/siracusa-ai) 的作者及社区贡献者。

本组织为非官方同人研究项目。封面与章节设计沿用 ArkGuardRL-Core 和 ArkHarness。游戏相关素材归鹰角网络及相应权利人所有，各项目和数据集分别遵循各自的许可条款。
