# Project Mystery —《诡秘之主》Minecraft Mod

> 在未知中承担风险，通过扮演消化力量，逐步成为非凡者。

- **当前版本：** `0.0.1-1.20.1`
- **开发阶段：** M1 功能闭环 Alpha
- **技术基线：** Minecraft Java 1.20.1 · Forge 47.4.20 · Java 17

Project Mystery 是一个以魔药、序列、扮演和失控风险为核心的 Minecraft 生存冒险 Mod。
玩家从普通人开始，通过探索获得神秘学知识和材料，在坩埚中调配魔药，服药晋升序列，
并通过符合序列身份的行为逐步消化力量。

## 快速链接

- [在线资料站](https://herdeny.github.io/Lord-of-Mysteries/)
- [GitHub 仓库](https://github.com/Herdeny/Lord-of-Mysteries)
- [问题反馈](https://github.com/Herdeny/Lord-of-Mysteries/issues)
- [设计文档 v0.4](https://github.com/Herdeny/Lord-of-Mysteries/blob/main/docs/Project_Mystery_Mod_Design_Doc_v0.4.pdf)
- [M1 实现记录](https://github.com/Herdeny/Lord-of-Mysteries/blob/main/docs/M1_PLAN.md)

## 当前可玩内容

### 占卜家序列 9

- **灵视：** 持续消耗灵性，以彩色灵界粒子标记 32 格内实体的阵营与危险。
- **危险直觉：** 致命攻击到来时有 35% 概率避开该次伤害，冷却 30 秒。
- **简易占卜：** 消耗 15 灵性探查附近危险；结果会根据可信度显示为清晰、模糊或错误。
- **扮演消化：** 清晰占卜、克制使用能力等行为提升消化度；过度占卜会受到惩罚。

### 魔药与晋升

1. 制作坩埚，并收集灵性草药、占卜水晶和可选的月华水。
2. 按顺序把材料放入坩埚，空手点击开始炼制。
3. 使用营火、灵魂营火、火或岩浆控制温度。
4. 经过 1200 tick 后获得完美、完整、瑕疵魔药，或污染失败产物。
5. 普通人服用占卜家魔药后晋升序列 9，灵性上限提升到 122。

### 污染与失控

- 污染会在 25、50、75 和 100 点进入更危险的检定阶段。
- 默认 `recoverable` 模式会让玩家倒地并生成占卜家失控体。
- 服务器也可选择 `permanent` 或 `death` 失控模式。
- 占卜家失控体拥有独立实体类型、灵性干扰、紫色粒子和破碎特性掉落。

### 封印物与仪式

- **永燃火柴盒：** 点燃灵魂火，对失控体造成额外伤害；每次使用增加 15 失控压力。
- **净化封印仪式：** 夜晚晴天把永燃火柴盒、纯净水×3、青兰花×5、白蜡烛×8
  放上仪式祭坛，完成后封印火柴盒的效果与代价。

### 世界探索

- 主世界会低概率生成废弃调查员营地。
- 营地包含熄灭营火、破损帐篷、木桶和调查箱。
- 调查箱可能提供残缺手稿、灵性草药、占卜水晶和其他早期材料。
- `structure_generation_rate` 可控制生成倍率。

## 默认按键

| 按键 | 功能 |
|---|---|
| `V` | 开启或关闭灵视 |
| `B` | 使用简易占卜 |
| `N` | 打开非凡者档案与知识手册 |

所有按键都可在 Minecraft 控制设置中修改。

## 安装

1. 安装 Minecraft Java Edition 1.20.1。
2. 安装 Forge 47.4.20。
3. 下载构建生成的 `Lord of Mysteries-0.0.1-1.20.1.jar`。
4. 把 Jar 放入游戏目录的 `mods/` 文件夹。
5. 启动对应的 Forge 1.20.1 配置。

## 从源码构建

需要 JDK 17：

```bash
./gradlew compileJava test
./gradlew build
```

构建产物位于 `build/libs/`。

## 当前限制

- 灵视暂时使用服务端定向粒子，客户端实体描边仍在开发。
- 占卜家失控体暂时复用原版僵尸模型。
- 净化封印使用祭坛库存表达材料，多方块圆阵检测仍待深化。
- 调查营地目前是轻量程序结构，完整任务链尚未实装。
- 观众、猎人、灰雾空间和组织任务属于后续里程碑。

## 路线图

| 里程碑 | 状态 | 内容 |
|---|---|---|
| M0 | 已完成 | Forge 工程、Capability、注册、配置和测试骨架 |
| M1 | 功能闭环 Alpha | 占卜家序列 9、炼药、扮演、失控、封印仪式、调查营地 |
| M2 | 规划中 | 观众/猎人序列 9-8、通用仪式深化、多人同步、灰雾基础 |
| M3 | 规划中 | 序列 7、更多途径、Boss、任务链、结构和世界事件 |
| M4 | 规划中 | 平衡、性能、兼容、存档迁移和 MVP 1.0 |

## IP 与授权说明

本项目是受《诡秘之主》启发的非官方、非商业同人项目，未获得原作权利人、
Mojang 或 Microsoft 的授权、认可或赞助。

- 原创代码与机器可读逻辑：
  [`GPL-3.0-or-later`](https://github.com/Herdeny/Lord-of-Mysteries/blob/main/LICENSE)。
  允许学习、修改和分发，但发布修改版时必须保留许可并提供对应源码。
- 原创文档与原创美术：
  [`CC BY-NC-SA 4.0`](https://github.com/Herdeny/Lord-of-Mysteries/blob/main/ASSET_LICENSE.md)。
  要求署名、非商业、相同方式共享。
- 原作、Minecraft、Forge 与其他第三方名称、设定、素材和商标不在项目授权范围内。

完整边界与权利人联系流程见
[`NOTICE.md`](https://github.com/Herdeny/Lord-of-Mysteries/blob/main/NOTICE.md)。

**NOT AN OFFICIAL MINECRAFT PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG
OR MICROSOFT.**

## 参与贡献

欢迎提交代码、测试、翻译、文档、原创美术和玩法设计。请先阅读
[`CONTRIBUTING.md`](https://github.com/Herdeny/Lord-of-Mysteries/blob/main/CONTRIBUTING.md)，
使用 Issue 表单讨论较大改动，并通过 `git commit -s` 添加 DCO 签署。

- [M2 里程碑](https://github.com/Herdeny/Lord-of-Mysteries/milestone/1)
- [待处理 Issues](https://github.com/Herdeny/Lord-of-Mysteries/issues)
- [安全报告](https://github.com/Herdeny/Lord-of-Mysteries/security/advisories/new)

---

最后更新：2026-07-03
