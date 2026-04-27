# ⚔️ MythicMobs 怪物生成器

> 一个直观的 Web 工具，用于生成 [MythicMobs](https://git.mythiccraft.io/mythiccraft/MythicMobs) 插件的怪物 YAML 配置文件。

## 功能

- **可视化配置**：通过表单界面配置 MythicMobs 怪物的所有属性
- **实时 YAML 预览**：右侧面板实时显示生成的 YAML 配置
- **一键导出**：复制到剪贴板或下载为 `.yml` 文件
- **完整配置支持**：
  - 怪物基础属性（类型、显示名称、生命、攻击、护甲等）
  - 生物类型覆盖所有 Minecraft 生物（亡灵、敌对、被动）
  - 选项开关（阻止随机装备、持久化、消失、沉默等）
  - 装备配置（支持所有装备槽位 + 掉落概率）
  - 掉落物配置（经验 + 自定义物品 + 概率）
  - 技能系统（技能名称 + 触发条件 + 概率）
  - AI 目标选择器与攻击目标选择器
  - 等级修正系统（每级生命/攻击/护甲加成）
  - 击杀消息自定义
  - 坐骑、伪装、世界/生物群系过滤

## 使用方法

1. 打开 [https://hecrereed.github.io/mythicmobs-generator](https://hecrereed.github.io/mythicmobs-generator)
2. 在左侧表单中配置怪物的各项属性
3. 右侧实时预览 YAML 配置
4. 点击「复制 YAML」或「导出 .yml」获取最终配置
5. 将导出的 `.yml` 文件放入 MythicMobs 的 `Mobs/` 文件夹即可

## YAML 示例

```yaml
SkeletalKing:
  Type: WITHER_SKELETON
  Display: '&c&l骷髅王'
  Health: 200
  Damage: 30
  Armor: 10
  Options:
    MovementSpeed: 0.3
    AttackSpeed: 0.5
    KnockbackResistance: 0.5
    FollowRange: 32
    MaxCombatDistance: 50
    PreventRandomEquipment: true
    PreventBlockInfested: true
    PreventOtherDrops: true
    Persistent: true
    Despawn: true
    Collision: true
  Equipment:
  - DIAMOND_SWORD:1
  - DIAMOND_HELMET:1
  - NETHERITE_CHESTPLATE:1
  - NETHERITE_LEGGINGS:1
  - NETHERITE_BOOTS:1
  Drops:
  - exp 50 1
  - DIAMOND 3 0.5
  - NETHERITE_SCRAP 1 0.2
  Skills:
  - skill{s=LightningStrike} ~onDamaged 0.3
  - skill{s=HealSelf} ~onSpawn
  AIGoalSelectors:
  - clear
  - meleeAttack
  - randomStroll
  - lookAtPlayers
  AITargetSelectors:
  - clear
  - attacker
  - players
  LevelModifiers:
    Health: 5
    Damage: 1
    Armor: 0.5
  KillMessages:
  - '<mob.name> 击杀了 <trigger.name>'
```

## 本地开发

```bash
# 克隆仓库
git clone https://github.com/hecrereed/mythicmobs-generator.git

# 直接打开 index.html 即可使用
open index.html
```

无需任何构建工具或依赖，纯 HTML/CSS/JS 单页应用。

## 技术栈

- 纯 HTML5 + CSS3 + JavaScript (ES6+)
- 无外部依赖
- 支持移动端响应式布局

## 开源协议

MIT

## 相关链接

- [MythicMobs Wiki](https://git.mythiccraft.io/mythiccraft/MythicMobs/-/wikis/home)
- [MythicMobs Spigot 页面](https://www.spigotmc.org/resources/mythicmobs.5702/)
