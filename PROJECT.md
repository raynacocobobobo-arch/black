# 黑圣物 · Black Reliquary V3.6.5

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

V3.6.3（当前交互约定）：奇物始终跟随地图，不设跨区、仅商人、隐藏风险等开关；同区商人、低收益、风险及全部互动默认显示。只保留当前地图的名称/道具搜索，切换地图清空搜索。特殊任务/教程索引独立放在机制速查。旧链接的确切奇物 ID 可自动定位其地图，但不得混合展示多地图。

V3.6.4：击杀顺序沿用 V3.5.1 的 enemy-art.js（window.BR_ENEMY_ART）原始全身骨骼合成图及其已有别名，不使用 assets/index/enemy-images.js 局部头像。全图 contain 展示、点击放大；没有匹配全身图时显示 Wiki 链接，不冒用头像。

V3.6.5：从历史 V3.5.1 index.html（2b623acc33b948bc100e109bc7e6b10d7743ff48）恢复完整敌人索引，保留原有地区/难度判断及原图；未知出现条件放在明确标注的特殊/历史索引。巨石拟态 Cactonid Supterpath（cact_hermit）使用原全身图。敌人原图以 enemy-art.js 与历史 portraits.js 的首领图为准，不用头像替代。