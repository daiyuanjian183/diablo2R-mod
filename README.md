# shu

**《暗黑破坏神 II 重制版》离线与局域网玩法模组**  
*A gameplay overhaul for Diablo II: Resurrected · Offline and LAN*

[![Version](https://img.shields.io/badge/version-0.7.5-orange)](https://github.com/daiyuanjian183/diablo2R-mod/releases/tag/shu-v0.7.5)
![D2R](https://img.shields.io/badge/D2R-3.2.92777-green)
[![D2RLoader](https://img.shields.io/badge/D2RLoader-1.3.1--beta-blue)](https://d2rloader.net)

**[下载 shu v0.7.5 完整包 · 72.51 MB](https://github.com/daiyuanjian183/diablo2R-mod/releases/download/shu-v0.7.5/shu-v0.7.5-full.zip)**　｜　[本版说明与校验值](https://github.com/daiyuanjian183/diablo2R-mod/releases/tag/shu-v0.7.5)　｜　[所有版本](https://github.com/daiyuanjian183/diablo2R-mod/releases)

> 仅供离线单机和局域网使用，请勿在战网加载。安装前请备份角色、共享仓库和公会记录。  
> Offline and LAN only. Do not connect to Battle.net. Back up your saves, shared stash and guild records before installing.

## v0.7.5 · 两款原创符文之语 / Original runewords

新制作的**精华**和**破军**都获得了**不可摧毁**。装备时自动开启光环，右键可以留给其他技能。

| 符文之语 | 孔数与镶嵌顺序 | 装备光环 | 新版变化 |
| --- | --- | --- | --- |
| 精华 | 2 孔 · 艾尔 1 → 艾欧 16 | 15～20 级定罪 | 用不可摧毁替换 +3～5 所有技能 |
| 破军 | 4 孔 · 沙伊 13 → 乌姆 22 → 玛尔 23 → 伊司特 24 | 15～20 级破甲 | 用不可摧毁替换配方中的 20% 撕裂伤口。武器仍保留乌姆的 25% |

旧成品保留原属性。想留下旧词缀，建议另备底材制作。若要清孔，把装备、15 号海尔和一张回城卷轴放进赫拉迪姆魔盒合成。**原有符文会全部消失，重做会重新随机生成数值。** 15 号海尔可在第一幕阿卡拉的「杂项」购买。

Newly made 精华 (El → Io) and 破军 (Shael → Um → Mal → Ist) are indestructible. Existing items keep their rolls. Clearing sockets destroys the inserted runes.

## 安装 / Installation

1. 完全退出游戏。备份原有的 `mods\shu` 和下方列出的存档目录。
2. 下载[完整包](https://github.com/daiyuanjian183/diablo2R-mod/releases/download/shu-v0.7.5/shu-v0.7.5-full.zip)，将旧 `shu` 移出 `mods`，把压缩包内的 `shu` 文件夹放进游戏的 `mods` 目录。确认目录为 `mods\shu\shu.mpq`。
3. 使用 D2RLoader 1.3.1-beta 选择 `shu`。主菜单应显示 **v0.7.5**。完整包已编译，无需添加 `-txt`。局域网玩家请统一游戏、MOD、启动器和插件版本。

[Download the full package](https://github.com/daiyuanjian183/diablo2R-mod/releases/download/shu-v0.7.5/shu-v0.7.5-full.zip). Exit the game, back up your files and move the previous `shu` folder out of `mods`. Extract `shu` into `mods` and select it in D2RLoader. Check for **v0.7.5** on the main menu. The ZIP includes compiled tables. Use the release ZIP for installation. GitHub's Source code archives contain the repository snapshot.

### 存档兼容性 / Save compatibility

| 备份内容 | 常用路径 |
| --- | --- |
| 人物与共享仓库 / Characters and shared stash | `%USERPROFILE%\Saved Games\Diablo II Resurrected\mods\shu` |
| 公会记录 / Guild records | `%LOCALAPPDATA%\ShuGuild` |

本模组使用 `extended` 存档格式。切回原版或其他模组之前请备份。公会进度由房主保存。回退版本时，请同时恢复对应版本的 MOD、人物、共享仓库和公会记录。

This mod uses the extended save format. The host keeps the guild records. Restore matching versions of the mod, characters, shared stash and guild files when rolling back.

## 从第四幕出发 / Act IV guild

- **神秘的公会**　按 Q 阅读第四幕任务日志里的信。从混沌要塞储藏箱往左下走，在红旗前进圆形红门。找会长奥伦接下委托，看到「亡灵 0/3」再去王陵。接任务前的击杀不计数。
- **黑焰圣殿**　从公会铁匠左边两只火盆之间的尖拱红门进入。每局可挑战一次超级迪亚波罗「黑毛」，击杀必掉一枚未鉴定的「毁灭」，全队共享。
- **公会服务**　维恩用完美骷髅兑换未鉴定暗金和符文。铁匠可指定打孔，训练场可比较装备伤害。详细步骤见完整包内的 `使用说明.txt`。
- **召唤同伴**　角色达到 30 级后，野蛮人、圣骑士和女巫可以分别学习召唤先祖马道克、血王和闪电亡魂。技能升级后请重新召唤。

Enter the guild through the red portal near the Act IV stash. Accept the guild master's quest before fighting in the tombs. The arched portal beside the smith leads to a separate boss encounter that drops one unidentified Annihilus per game.

## 简介 / Overview

**中文**

shu 是一个以"重做佣兵体系"和"打通抗性穿透"为核心的大型玩法模组。它不改变游戏的整体框架，而是重写了五大佣兵的技能构成，并为六个伤害系别提供了可成长、可破免的抗性穿透手段。

**English**

shu reworks all five mercenary archetypes and gives each damage type a way to pierce enemy resistance.

## 核心特性 / Features

### 一、五大佣兵全面重做 / Five mercenaries reworked

| 幕 / Act | 佣兵 / Mercenary | 核心机制 / Core mechanics |
| --- | --- | --- |
| 1 | 罗格射手 / Rogue Scout | 内视索敌 + 魔法箭 / 连珠箭 + 救赎 / 狂热光环 |
| 2 | 沙漠佣兵 / Desert Mercenary | 戳刺 + 偷取生命诅咒 + 六系光环 + 30% 压碎性打击 |
| 3 | 铁狼法师 / Eastern Sorcerer | 拯救光环 + 五技能 + 寒冰护甲 + 元素精通 |
| 4 | 死灵法师 / Act IV Necromancer | 审判光环 + 诅咒 + 骨系输出 + 盾牌槽 |
| 5 | 野蛮人 / Barbarian | 专注光环 + 战斗体制 + 狂战士 + 全装备槽 |

**所有佣兵可装备 10 个物品槽位，含盾牌。**
*Every mercenary can equip up to 10 item slots, shields included.*

### 二、抗性穿透示例 / Resistance pierce examples

| 系 / Type | 技能 / Skill | 效果 / Effect |
| --- | --- | --- |
| 火 / Fire | 火焰支配、毁天灭地 | 每级 -2% 敌人火抗 + 破火免疫 |
| 冰 / Cold | 飓风 | 每级 -2% 敌人冰抗 + 破冰免疫 |
| 电 / Lightning | 闪电支配 | 每级 -2% 敌人电抗 + 破电免疫 |
| 毒 / Poison | 剧毒藤蔓 | 每级 -2% 敌人毒抗 + 破毒免疫 |
| 物理 / Physical | 钢铁之肤、圣盾术 | 每级 -2% 敌人物抗 + 破物免疫 |

### 三、八大职业束缚恶魔 / Bind Demon for all classes

**术士的束缚恶魔作为独立技能提供给其余七个职业，位于各自技能树第 6 行（等级 30 解锁），共享同一套恶魔类型。**

*The Warlock's Bind Demon is provided as an independent skill for the other seven classes, on row 6 of each skill tree (unlocks at level 30). All variants share the same demon type.*

### 四、其他改动 / Other changes

- 背包扩容至 13 × 8 / Inventory expanded to 13 × 8
- 鉴定书、传送书堆叠上限 100 / Tomes stack to 100
- 佣兵可装备盾牌 / Mercenaries can equip shields
- 德鲁伊毒素伤害上限提升 50% / Druid poison damage ceiling +50%

## 第三方组件 / Third-party components

**本模组打包分发了以下第三方 D2RLoader 插件。它们由各自作者开发，版权归原作者所有，此处仅为整合分发，遵循原始许可条款。**

**This mod bundles the following third-party D2RLoader plugins. Each is developed and owned by its respective author and is redistributed here as part of an integrated package, subject to the original terms.**

| 插件 / Plugin | 版本 / Version | 作者 / Author |
| --- | --- | --- |
| Bind And Summon | 1.4.4-embedded110 | yinyin333333 |
| Multi Mercenary | 0.4.11 | yinyin333333 |
| Monster Display | 1.5.8-altf4-teardown-fix | yinyin333333 |
| RuffnecKk MapSense | 2.1.1 | RuffnecKk |
| RuffnecKkMapSenseMapgen.exe | （MapSense 组件 / MapSense component） | RuffnecKk |
| Remote Stash | 2.3.4 | RuffnecKk |

### 插件功能说明 / What each plugin does

- **Bind And Summon** — 让束缚恶魔与召唤物在退出游戏后保留 / persists bound demons and summons across sessions
- **Multi Mercenary** — 支持多个佣兵 / support for multiple mercenaries
- **Monster Display** — 怪物信息显示增强 / enhanced monster information display
- **RuffnecKk MapSense** — 地图与小地图增强 / automap and minimap enhancements
- **Remote Stash** — 远程仓库 / remote stash access

公会玩法由 shu 的公会插件提供。局域网请保持插件配置一致。

## 兼容性 / Compatibility

| 项目 / Item | 版本 / Version |
| --- | --- |
| Diablo II: Resurrected | 3.2.92777 |
| D2RLoader | 1.3.1-beta |
| 存档格式 / Save format | extended |

## 已知限制 / Known limitations

**中文**

1. **克隆版束缚恶魔的恶魔不会存入存档** —— `BindAndSummon` 插件按技能名识别，只对术士原版生效。其余七个职业每次进游戏需重新束缚。
2. **佣兵面板只显示 3 个技能图标** —— 这是界面限制，技能本身（最多 5～6 个）全部生效。
3. 部分技能沿用现有图标。

**English**

1. **Bound demons from cloned skills do not persist.** The BindAndSummon plugin identifies skills by name and only recognizes the Warlock's original. The other seven classes must re-bind each session.
2. **The mercenary panel shows only 3 skill icons.** This is a UI limit. All skills (up to 5–6) are active.
3. Some skills reuse existing icons.

---

## 致谢 / Credits

- **yinyin333333** — D2RLoader 本体及多个插件
- **RuffnecKk** — MapSense 地图增强与远程仓库
- **D2RLoader 社区** — 插件 SDK 与文档

---

## 联系 / Contact

- GitHub [@daiyuanjian183](https://github.com/daiyuanjian183)
- 问题反馈请使用 [Issues](https://github.com/daiyuanjian183/diablo2R-mod/issues)

---

## 免责声明 / Disclaimer

**本模组为玩家自制（fan-made）内容，与 Blizzard Entertainment 无任何关联，未获其授权或认可。使用本模组需要你拥有合法的《暗黑破坏神 2：重制版》游戏副本。本模组不包含任何 Blizzard 的原始游戏资源。**

*This is fan-made content, not affiliated with, authorized, or endorsed by Blizzard Entertainment. Using it requires a legitimate copy of Diablo II: Resurrected. This mod contains no original Blizzard game assets.*

---

## 开发基准 / Development baseline

玩家直接使用上方的完整包。自行改表时，根表与 `base/` 表应来自同一版游戏，`Data/global/dataversionbuild.txt` 应为 `92777`。修改 TXT 表后再执行 `d2rl compile shu`，等待编译结束并重启游戏。

If you edit the data tables, keep the base and mod tables on build 92777. Run `d2rl compile shu` after your changes and restart the game when compilation finishes.

[查看历史版本 / Release history](https://github.com/daiyuanjian183/diablo2R-mod/releases)
