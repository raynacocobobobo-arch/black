# 黑圣物 · Black Reliquary V3.6.2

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

V3.6：奇物图鉴完整性与采购收益分离；游戏实际汉化/英文原名优先，旧译及 ID 保留搜索。主页面使用模块化代码，不覆盖独立人物/BOSS 页面（V3.5.1 历史成果）。

V3.6.1：奇物默认全地图；地图按钮缩小范围，名称/旧译/ID 搜索自动跨区，商人可独立筛选。可用 `index.html?view=curio&q=thrall_vendor` 直达。静态代码版本参数防止旧脚本与新版 HTML 混用。

V3.6.2：默认严格当前地图，搜索与商人筛选不跨区；显式跨区或无地图参数的直达查询才跨区。地图 ID desert 对应数据 day/cove，地区名标在奇物卡。地图直达 `?view=curio&map=desert`。
