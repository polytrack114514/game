# 不/存在的逐梦者：银葱之森

> **The Non-Existent Dreamer: Silver Onion Forest**

[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Live-brightgreen?logo=github)](https://polytrack114514.github.io/NOExistenceN2/)
[![HTML5](https://img.shields.io/badge/HTML5-Game-orange?logo=html5)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-yellow?logo=javascript)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![License](https://img.shields.io/badge/License-MIT-blue)](LICENSE)

---

## 中文

一款基于 HTML5 的网页文字冒险 RPG 游戏。

### 游戏简介

在银葱之森中，你将组建公会、招募成员、锻造武器、挑战 BOSS，展开一段奇幻冒险旅程。

### 在线游玩

👉 [点击进入游戏](https://polytrack114514.github.io/NOExistenceN2/)

### 版本列表

| 版本 | 名称 | 说明 |
|------|------|------|
| V1.8.0 | **剧情与平衡版** | 丰富剧情分支（流浪商人、神秘遗迹）、优化战斗数值、剧情分支统计 |
| V1.7.0 | **全面修复增强版** | 修复16项关键BUG、附魔/天赋/战斗系统全面修复、存档兼容性优化 |
| V1.6.3 | **塔与附魔增强版** | 附魔战斗效果全面生效、修复9项BUG、天赋与塔战斗优化 |
| V1.6.0 | 羁绊与无尽之塔版 | 羁绊系统、无尽之塔、武器附魔 |
| V1.5.0 | 天赋与公会版 | 天赋树系统、任务板、声望等级、设施建造 |
| V1.4.5 | 剧情版 | 命运抉择剧情事件、6位角色个人支线、终极BOSS狂暴机制 |
| V1.4.0 | 修复版 | 修复9项BUG、场景切换修复、存档成员修复 |
| V1.3.7 | 优化版 | 修复血量负数BUG、最新修复与优化 |
| V1.3.5 | 神话版 | 6人队伍、神话武器、独立锻造系统 |
| V1.3.0 | 完整版 | 存档管理、导航系统、全部内容 |
| V1.2.0 | 扩展版 | 5人队伍、新角色、7个BOSS |
| V1.1.0 | 强化版 | 界面优化、游戏截图、完整内容 |
| V1.0.0 | 正式版 | 全新UI、成就系统、9个BOSS |
| V0.7.2 | 存档版 | 多存档系统、3个存档槽、进度保存 |
| V0.6.6 | 测试版 | 界面优化、新增功能、实验性质 |
| V0.6.4 | 早期版 | 基础战斗、简单界面、测试版本 |

### V1.8.0 新增内容

- **丰富剧情分支** — 新增流浪商人、神秘遗迹等剧情事件
- **优化战斗数值** — 敌人强度与技能倍率调整
- **剧情分支统计** — 记录你的关键抉择

### V1.7.0 修复内容

- 修复附魔系统使用数组索引绑定 BUG（改为 weapon.enchant 属性，解决增删武器后附魔错乱）
- 修复附魔效果在战斗中完全不生效 BUG（attack 集成狂暴/精准/灼烧/汲取/冰冻，enemyTurn 集成守护/荆棘，winBattle 集成血族）
- 修复 winBattle() 塔战斗统计重复计数 BUG（提前返回 towerWin）
- 修复 winBattle() 经验只给第一个成员 BUG（改为所有存活成员获得经验）
- 修复 towerWin() 天赋点只给第一个成员 BUG（改为随机存活成员获得）
- 修复附魔大师成就判定逻辑错误（改为统计所有武器附魔种类）
- 修复 updateTalentEffects() 空函数 BUG（加载存档后重新应用所有天赋效果）
- 修复存在之路 maxHp 乘法累积 BUG（改为基于 baseMaxHp 计算加成比例）
- 修复 switchScene tab 按钮高亮状态不更新 BUG（使用 data-scene 属性匹配）
- 修复道具治疗固定作用于第一个成员 BUG（改为治疗当前出战成员）
- 修复增益效果每次行动消耗而非每场战斗消耗 BUG（改为每场战斗消耗）
- 修复防御增益在必杀反击中乘法放大伤害 BUG（改为除法减伤）
- 修复切换场景后成员列表未刷新 BUG
- 修复存档加载时旧版存档缺少新字段导致崩溃 BUG（增加兼容性检查）
- 修复附魔卷轴不足时无提示 BUG
- 修复部分 UI 文本显示异常 BUG

### V1.6.3 修复内容

- 修复附魔系统使用数组索引绑定 BUG（改为 weapon.enchant 属性，解决增删武器后附魔错乱）
- 修复附魔效果在战斗中完全不生效 BUG（attack 集成狂暴/精准/灼烧/汲取/冰冻，enemyTurn 集成守护/荆棘，winBattle 集成血族）
- 修复 winBattle() 塔战斗统计重复计数 BUG（提前返回 towerWin）
- 修复 winBattle() 经验只给第一个成员 BUG（改为所有存活成员获得经验）
- 修复 towerWin() 天赋点只给第一个成员 BUG（改为随机存活成员获得）
- 修复附魔大师成就判定逻辑错误（改为统计所有武器附魔种类）
- 修复 updateTalentEffects() 空函数 BUG（加载存档后重新应用所有天赋效果）
- 修复存在之路 maxHp 乘法累积 BUG（改为基于 baseMaxHp 计算加成比例）
- 修复 switchScene tab 按钮高亮状态不更新 BUG（使用 data-scene 属性匹配）

### V1.6.0 新增内容

- **羁绊系统** — 成员间战斗积累羁绊值，解锁队伍加成与羁绊连携技
- **无尽之塔** — 无限层数挑战模式，每5层奖励塔币，可在塔币商店兑换附魔卷轴
- **武器附魔系统** — 6种附魔效果（狂暴/精准/灼烧/汲取/血族/冰冻/荆棘/守护），战斗内实时生效

### V1.5.0 新增内容

- **天赋树系统** — 6角色 x 3路线 x 3级 = 54个天赋节点，每2级获得1天赋点
- **任务板系统** — 6个任务模板，每日刷新3个，奖励金币/声望/经验/天赋点
- **声望等级系统** — 10个等级（初来乍到 → 银葱之王），声望解锁新区域
- **设施建造系统** — 训练场/铁匠铺/图书馆，各5级，提升公会能力

### 游戏特色

- **公会管理** — 训练成员、采集资源、锻造武器
- **回合制战斗** — 普通攻击、技能、药水、合体技
- **多 BOSS 挑战** — 从普通到终极，层层递进
- **存档系统** — 3个存档槽，随时保存进度
- **武器锻造** — 普通/稀有/传奇/神话四个品质
- **剧情系统** — 随机事件与角色个人支线
- **天赋树** — 6角色独特天赋路线
- **设施建造** — 升级公会设施获得永久加成

### 创作者

**无人机**

二创请注明原创作者 | 感谢支持

---

## English

A web-based text adventure RPG game built with HTML5.

### Game Introduction

In the Silver Onion Forest, you will build a guild, recruit members, forge weapons, challenge bosses, and embark on a fantasy adventure.

### Play Online

👉 [Click to Play](https://polytrack114514.github.io/NOExistenceN2/)

### Features

- **Guild Management** — Train members, gather resources, forge weapons
- **Turn-based Combat** — Normal attacks, skills, potions, combo techniques
- **Multi-Boss Challenges** — Progress from normal to ultimate bosses
- **Save System** — 3 save slots to preserve your progress anytime
- **Weapon Forging** — Common, Rare, Legendary, and Mythic qualities
- **Story System** — Random events and character side quests
- **Talent Trees** — Unique talent paths for 6 characters
- **Facility Building** — Upgrade guild facilities for permanent bonuses

### Creator

**无人机 (Drone)**

Please credit the original author for derivative works. Thank you for your support!

---

## Tech Stack

- HTML5
- CSS3
- JavaScript
- Tailwind CSS
