# 黑圣物 · Black Reliquary V3.3

静态实战手册，GitHub Pages，主入口 index.html。目标是二三级开荒、优先直接伤害与高收益、减少无意义采购；不为了每种奇物都买补给。保持手机端紧凑、分区清楚、图片与结果对应。

| 任务 | 文件 |
|---|---|
| 页面结构、导航、静态机制说明 | index.html |
| 页面样式 | styles/main.css |
| 补给、奇物、净收益分级、配队、地区机制 | data/prep.js |
| 击杀顺序、怪物与难度资料 | data/enemies.js |
| 饰品采购推荐 | data/gear.js |
| 补给、奇物、敌人交互逻辑 | scripts/prep.js |
| 饰品与页面切换逻辑 | scripts/gear.js |
| 图片专用数据（勿全文读取） | assets/index/ 下的四个 JS 文件 |
| 独立人物/BOSS 页面 | guide.html；portraits.js、enemy-art.js 为专用图片数据 |

原始 V3.2 采购、奇物优先级、装备及战术建议保留；图像与本地状态键保持兼容。静态资源采用相对路径，不需要后端或构建步骤。游戏机制以已有来源和 Wiki 核实为准，区分已核实事实与建议。
