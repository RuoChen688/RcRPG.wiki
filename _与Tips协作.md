## 与 Tips 协作

Tips 一款多功能显示插件

https://github.com/SmallasWater/Tips/releases

可用的变量名参考 [#Tips-变量名](#tips-变量名) 在使用 Tips 之前你应先关闭本插件的相关显示避免冲突。

### 关闭自带显示

在使用 Tips 时需先将 `./RcRPG/Config.yml` 文件中的 `聊天显示`、`顶部显示`、`底部显示` 关闭。

```yaml
聊天显示: ""
# "§e[@prefix§e][§bLV.@level§e]§6@name§d>>>§f@message"

顶部显示: ""
# "§eLV.@level§6 @name"

底部显示: ""
# "§a玩家:§e @name §f||§a 等级:§e @level§f ||§a 经验:§e @exp§c/§e@maxexp§f ||§a 公会:§e @guild@n§a血量:§e @hp§c/§e@maxhp§f ||§a 称号:§e @prefix§f ||§a 金币:§e @money§f ||§a 点券:§e @point"

经验增加提示: "你获得了@exp点经验"
等级增加提示: "你提升了@level等级，达到了@newLevel"
经验增量: 100
最大等级: 100
等级增加血量: "5:2"
金币增加提示: "你获得了@money金币"
点券增加提示: "你获得了@point点券"
初始称号: "无称号"
初始公会: "无公会"
公会初始人数: 10
公会创建初始资金: 1000
公会升级金币:
  - "1:1000"
  - "2:2000"
  - "3:3000"
  - "4:4000"
公会升级人数:
  - "2:15"
  - "3:20"
  - "4:25"
  - "5:30"
```

### Tips 变量名

| 变量名 | 描述 |
| ------ | ---- |
| {rcrpg_exp} | 玩家当前等级的经验 |
| {rcrpg_max_exp} | 玩家当前等级最大经验 |
| {rcrpg_level} | 玩家当前的等级 |
| {rcrpg_prefix} | 玩家当前佩戴的称号 |
| {rcrpg_guild} | 玩家当前加入的公会 |