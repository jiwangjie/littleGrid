# Changelog

## [0.5.0](https://github.com/jiwangjie/littleGrid/compare/v0.4.0...v0.5.0) (2026-12-17)


### 新增

* add project task decomposition, gantt board, deadline alerts, member workspace and docs ([aa6d025](https://github.com/jiwangjie/littleGrid/commit/aa6d025d151f94c1a9baee5bfcb3927b938e4f0a))
* **api-export:** 跨表单全局导出支持责任人与未指派筛选 ([0cb97ff](https://github.com/jiwangjie/littleGrid/commit/0cb97ff65d01793da0eea6d494de963e70191ddc))
* **api:** 为健康检查接口增加数据库连通性探活 ([082df8b](https://github.com/jiwangjie/littleGrid/commit/082df8b7792602dd15a648bcc51aafe49ed85780))
* **api:** 实现整改表单后端服务与打包导出 ([5b20156](https://github.com/jiwangjie/littleGrid/commit/5b201568b56f6eb20f3c07580e4472c9edc43afb))
* **api:** 扩展整改状态模型与每日进度全量导出接口 ([28d2c86](https://github.com/jiwangjie/littleGrid/commit/28d2c86692926635ededcb64762ab96458a1bcad))
* **api:** 支持一次向全部或多名责任人批量下发多条问题 ([4257646](https://github.com/jiwangjie/littleGrid/commit/42576464be52cd1bd0d02f3e7fa150a77300c714))
* **api:** 支持共用表单自主填报模式与概览动态接口 ([ee2d6e5](https://github.com/jiwangjie/littleGrid/commit/ee2d6e53a835b944c7ac1c4819ddc27e101be8eb))
* **api:** 支持项目层级整改归属、管理员项目分权、批量转派与管理员进度填报 ([9630fd3](https://github.com/jiwangjie/littleGrid/commit/9630fd395142d3d7b792eed7739c58abb6b6a1f9))
* **api:** 新增整改复核确认与跨表单待复核队列 ([a925a7a](https://github.com/jiwangjie/littleGrid/commit/a925a7a9e50e14b0d09df63dbf2b30f85ba8ec8f))
* **api:** 新增整改期限与超期时效统计 ([5af24d4](https://github.com/jiwangjie/littleGrid/commit/5af24d4dbc8e874467567aa8576aae085ec53c1b))
* **api:** 补齐责任人进度占比报表与导出全量修复 ([d075f73](https://github.com/jiwangjie/littleGrid/commit/d075f73f3a96bb3d48796e2708da29d4747fa8b3))
* **export:** 按 UED 重构统一导出抽屉并补齐跨表单责任人与未指派筛选 ([17595da](https://github.com/jiwangjie/littleGrid/commit/17595da0931895e2911d96df95734d1acea7a0a1))
* **web-admin:** 升级表单列表管理控制台 ([1e6fcaf](https://github.com/jiwangjie/littleGrid/commit/1e6fcaf2d2fd6ece2a53af9a02633d82e4231a63))
* **web-admin:** 改为无边框侧栏与纸面工作区 ([77226d5](https://github.com/jiwangjie/littleGrid/commit/77226d5b33c25640d1bc4ee9527f48d00066d19b))
* **web-admin:** 新增跨表单待复核页 ([4e8e35a](https://github.com/jiwangjie/littleGrid/commit/4e8e35a3a891ca24abffa85a5999cb4974c26484))
* **web-admin:** 账号页与问题编辑弹窗统一新配色 ([09ec972](https://github.com/jiwangjie/littleGrid/commit/09ec9720dff89dbc2ef649c5b24465e552b6278a))
* **web-admin:** 重做表单列表为分组轻量行 ([ade5969](https://github.com/jiwangjie/littleGrid/commit/ade5969543dfc009f5ba06d496e23316c2f5f094))
* **web-admin:** 重组项目中心化管理看板、分权管理、批量指派转派与图标修复 ([952b8cb](https://github.com/jiwangjie/littleGrid/commit/952b8cbc097b6c5b3a116b9d8cde114352108597))
* **web-auth:** 重做登录页 ([fa9e8b7](https://github.com/jiwangjie/littleGrid/commit/fa9e8b76f4f8ce496adf4cf53a07fc8465ed33c9))
* **web-forms:** 升级表单问题配置工作台 ([d161b86](https://github.com/jiwangjie/littleGrid/commit/d161b8691ba18e85d4927d0e7e43acdb91ae8df2))
* **web-forms:** 工作台支持复核确认、整改期限与延期 ([ce08146](https://github.com/jiwangjie/littleGrid/commit/ce081465db5c500f06b52f6d38854e2ba2516f74))
* **web-forms:** 按 UED 重构统一导出抽屉并接入工作台与每日进度页 ([22303f2](https://github.com/jiwangjie/littleGrid/commit/22303f28f8295c98673e0c64c203ec6f0981c27b))
* **web-forms:** 新增逐条指派的添加问题抽屉 ([2a7ea57](https://github.com/jiwangjie/littleGrid/commit/2a7ea57572857ef5aef9445a53545cb80ba527f3))
* **web-forms:** 用一页式表单编辑取代四步向导 ([31dd878](https://github.com/jiwangjie/littleGrid/commit/31dd878e9832dac7e2deb0d569e7b6f3d6656ec4))
* **web-forms:** 重做表单工作台与侧滑复核 ([18a61c8](https://github.com/jiwangjie/littleGrid/commit/18a61c802ddbb7d4d87e182a792ba755d6343ae6))
* **web-form:** 新增复核与期限接口钩子和驳回原因组件 ([fc5dd33](https://github.com/jiwangjie/littleGrid/commit/fc5dd33dd67817aa2bb52d89f82c2b9f47447a20))
* **web-form:** 补充复核与期限字段并新增期限标记 ([d41d1f7](https://github.com/jiwangjie/littleGrid/commit/d41d1f7ede560a71790ad761d887ca36bbbb7e42))
* **web-member:** 升级成员端工程风导航、移动端卡片与项目整改在线填报 ([75c061e](https://github.com/jiwangjie/littleGrid/commit/75c061e6ab788cd261902f04a96a671c5db198a4))
* **web-public:** 升级公开填报端整改流程 ([50355e2](https://github.com/jiwangjie/littleGrid/commit/50355e2c207d01593e4cf642e6a4d31c0de371c6))
* **web-public:** 整改清单显示整改期限 ([c631b25](https://github.com/jiwangjie/littleGrid/commit/c631b25a9a378da1fb9c5ea42f1cae241c5fc8d0))
* **web-public:** 重做分享填报页为逐项提交 ([252cb1b](https://github.com/jiwangjie/littleGrid/commit/252cb1bb46af53555840240e6df61d65fb316716))
* **web-reports:** 升级 Recharts 进度图表工作台与导出交互 ([3a749df](https://github.com/jiwangjie/littleGrid/commit/3a749dffa26e81295a2dd8ddc44cee1c7e1a7cbd))
* **web-reports:** 报表页改用 Claude 色彩与排版式汇总 ([3164f0e](https://github.com/jiwangjie/littleGrid/commit/3164f0edf365853dd1d9e8f821c0d414397aa464))
* **web-reports:** 新增全局每日进度报表页 ([71d1493](https://github.com/jiwangjie/littleGrid/commit/71d14932d47d674d8e71cc6f3b8decda7df3d6ec))
* **web-reports:** 每日进度改用范围选择器并新增超期与时效 ([40ad10f](https://github.com/jiwangjie/littleGrid/commit/40ad10fd5de4ad2a82ae749e9ff330203cdc5df3))
* **web-reports:** 每日进度页与图表按 UED 重构并新增导出抽屉 ([0caf205](https://github.com/jiwangjie/littleGrid/commit/0caf20501e22c55d2a8321b7b473bb98ad792706))
* **web-shared:** 完整移植 violet DataTable 组件族与分页 Hook ([e416c0c](https://github.com/jiwangjie/littleGrid/commit/e416c0c710fbcbaa34b6a2bdeb8df30e81912ba6))
* **web-shared:** 引入 Claude 色彩主题与基础交互组件 ([5d3f954](https://github.com/jiwangjie/littleGrid/commit/5d3f95447114d24d0956c5d8e12f747c2eea6b37))
* **web-shared:** 引入 recharts 并扩展进度报表类型 ([2564571](https://github.com/jiwangjie/littleGrid/commit/2564571cdeabcfa19fe60d6f73eeb3bc3cc17d32))
* **web-shared:** 换成钴蓝配色与无衬线排版 ([df9289f](https://github.com/jiwangjie/littleGrid/commit/df9289ff8e7063bcf48bdb3550fd5d2a3b8faa21))
* **web-shared:** 新增 violet 风格 DataTable 并固定日期触发器宽度 ([62d45d7](https://github.com/jiwangjie/littleGrid/commit/62d45d7e373e2d5769a4805e7fce32894d79fdb2))
* **web-shared:** 新增列表悬停滑块、滚动区域与日期范围选择器 ([2b91b9a](https://github.com/jiwangjie/littleGrid/commit/2b91b9a6b31512d7537292067fd93c8d0384d3aa))
* **web-shared:** 新增本地日期格式化工具 ([0367d2c](https://github.com/jiwangjie/littleGrid/commit/0367d2cb6010ced6834ae483e3f4bd74ad562833))
* **web-shared:** 新增统一的页面与局部加载组件 ([03331c6](https://github.com/jiwangjie/littleGrid/commit/03331c62b8cb3697554a9ee0887d40a2ce2aa79c))
* **web-shared:** 灯箱支持分组与前后对比，图片渐进加载 ([aa55fee](https://github.com/jiwangjie/littleGrid/commit/aa55fee2f256a5e3aaa22d67fdb53065c5543ba7))
* **web-shared:** 统一 HeroUI 按钮卡片与上传格子外形 ([529122a](https://github.com/jiwangjie/littleGrid/commit/529122a524267e5c2fb216f4e799553b4f71ad42))
* **web-shared:** 重构为现代极简工程风主题并扩展项目与角色实体定义 ([69346da](https://github.com/jiwangjie/littleGrid/commit/69346da870d3d35b8c5cf583ac5e2700dbce22a0))
* **web:** 实现管理后台工作台与移动端分享填报页 ([27a5b54](https://github.com/jiwangjie/littleGrid/commit/27a5b54eea23b6ae6b2822dc01a2e397777b19bc))
* **web:** 按设计图重构移动端 C1-C5 分享填报体验 ([45f4ae9](https://github.com/jiwangjie/littleGrid/commit/45f4ae9df5d70cf17c264de5e19934954c3eb962))
* **web:** 按设计图重构管理后台工作台与四步建表向导 ([9473888](https://github.com/jiwangjie/littleGrid/commit/947388807d2466cc463afec779829c12fe096559))
* **web:** 搭建前端工程骨架与公共能力层 ([77b29eb](https://github.com/jiwangjie/littleGrid/commit/77b29ebc47f3ec935b7ae65a998591c6fb85ddd3))
* **web:** 支持一次批量添加多条问题并统一向全员或多人下发 ([824970d](https://github.com/jiwangjie/littleGrid/commit/824970d801fb6f66560e578bac97ba54ac0a1ec7))
* **web:** 收敛为管理员配置问题流程并全量替换 HeroUI 组件 ([bd2ef99](https://github.com/jiwangjie/littleGrid/commit/bd2ef991ca70925926d7d395e128205e02bb7ef9))
* **web:** 灯箱对齐 violet 视觉与动效，重构表单工作台进度与每日进度页 ([c87d46c](https://github.com/jiwangjie/littleGrid/commit/c87d46c7cb5adbef07455e68b2874a7ad6bd4ed6))
* **web:** 界面与流程重设计并补齐进度占比报表 ([1fac33b](https://github.com/jiwangjie/littleGrid/commit/1fac33bc69b9d5045999ca0e99f91ae5e7049498))
* **web:** 界面与流程重设计并补齐进度占比报表 ([#22](https://github.com/jiwangjie/littleGrid/issues/22)) ([1fac33b](https://github.com/jiwangjie/littleGrid/commit/1fac33bc69b9d5045999ca0e99f91ae5e7049498))
* **web:** 补充自主填报领域类型、名单实时解析器与状态徽章 ([75e4a4e](https://github.com/jiwangjie/littleGrid/commit/75e4a4e9cf2a0a998507439985a47167a3bb0fc7))
* **web:** 页面与列表加载改用进度条和骨架屏 ([254062b](https://github.com/jiwangjie/littleGrid/commit/254062b2646d0c82ae8a2f0c3d611d48c6edaaba))
* **workflow:** 升级整改工作流与每日进度全量导出 ([ef4c6c9](https://github.com/jiwangjie/littleGrid/commit/ef4c6c972eea440b0f2b20984c97657e82969de0))
* **workflow:** 升级整改工作流与每日进度全量导出 ([#21](https://github.com/jiwangjie/littleGrid/issues/21)) ([ef4c6c9](https://github.com/jiwangjie/littleGrid/commit/ef4c6c972eea440b0f2b20984c97657e82969de0))
* 待复核与整改期限，钴蓝配色与统一灯箱加载 ([984c36f](https://github.com/jiwangjie/littleGrid/commit/984c36f39f0bf9e64291ca14edb7ea6c98d8627d))
* 项目中心化重构、管理员分权管理、任务批量指派转派与现代工程风改版 ([01f9cb6](https://github.com/jiwangjie/littleGrid/commit/01f9cb622a4c2adf8259192a659bc599072822a5))


### 修复

* **api:** 清理 publicform 无效赋值并修正格式化 ([7e7e894](https://github.com/jiwangjie/littleGrid/commit/7e7e8947288810deff6790bcacdf66d43b3f6cfe))
* **web-forms:** 工作台拆分进度与动态页并修复期限异常 ([90757f8](https://github.com/jiwangjie/littleGrid/commit/90757f8672d6cd65b187a18569593e92272b19c0))
* **web-reports:** 增大图表画布高度并默认按完整日期范围展示数据 ([a1fd82c](https://github.com/jiwangjie/littleGrid/commit/a1fd82c766b902390a625e6def8e6301a519a3fd))
* **web-reports:** 统一图表定高对齐设计稿并用 DataTable 重构明细表 ([54aaf8c](https://github.com/jiwangjie/littleGrid/commit/54aaf8cec5fd751b581c514ecf23cd236edc8fce))
* **web-shared:** Sheet 改用 width 属性控制宽度避免类名覆盖冲突 ([c5fb29f](https://github.com/jiwangjie/littleGrid/commit/c5fb29f330c552a2d2a02f2d1fd4a746113ef9e4))
* **web-shared:** 分段切换无匹配值时隐藏滑块 ([69fe168](https://github.com/jiwangjie/littleGrid/commit/69fe168916afea233d6d9b6a533bdeb4fc418902))
* **web-shared:** 将悬停滑块与滚动区样式迁入组件层并补齐共享滚动封装 ([f1eaf43](https://github.com/jiwangjie/littleGrid/commit/f1eaf430fcef808ee2853eb57354b88720a3c659))
* **web-shared:** 消除 DataTable 合计行顶部双边框与圆角镂空 ([1049b06](https://github.com/jiwangjie/littleGrid/commit/1049b067933225cf981bc91868cc85df1bbfdb32))
* **web-shared:** 灯箱样式与交互对齐 violet ([a0b83d2](https://github.com/jiwangjie/littleGrid/commit/a0b83d2dd8d7dc5f2b3e2c3cfbfd7d96f2f5aa33))
* **web-shared:** 补齐灯箱开合与切图动效并统一正圆按钮和图标线宽 ([5b0ab71](https://github.com/jiwangjie/littleGrid/commit/5b0ab71f3a6eaf9cc4d208707ce3ea7595909070))
* **web-shared:** 说明提示改用浮层渲染避免被裁切 ([380529d](https://github.com/jiwangjie/littleGrid/commit/380529dfe6617ba9ffdf3e3d7f370683e7704065))
* **web-ui:** 修复 HeroUI v3 Switch 与 Checkbox 缺少可点击 Content 包装问题 ([d65127d](https://github.com/jiwangjie/littleGrid/commit/d65127d86e555267ba8c635233876a485bcb9ab9))
* **web-ui:** 全局修正 HeroUI 组件中文逐字折行问题 ([a24f278](https://github.com/jiwangjie/littleGrid/commit/a24f278aa9cf7ae0ec9d0e27d45263572c36aa6f))
* **web:** 修复 HeroUI Tabs 容器拉伸导致右侧出现多余灰条 ([af1cbc6](https://github.com/jiwangjie/littleGrid/commit/af1cbc63365acff445ed5010c547cfb5313bb7fb))
* **web:** 修复工作台滚动失效、统一 ScrollArea 并优化媒体缓存与预取 ([f2b2f80](https://github.com/jiwangjie/littleGrid/commit/f2b2f80540de87251c6c9265b692d9005b44347c))
* **web:** 封装 HeroUI SwitchRow 修复开关纵向居中堆叠并统一状态 Chip ([74d2163](https://github.com/jiwangjie/littleGrid/commit/74d21634aca472faa4e2fc2aba473235b3d17b67))


### 性能优化

* **api-media:** 补齐媒体接口强缓存与长度协商响应头 ([2359ab0](https://github.com/jiwangjie/littleGrid/commit/2359ab0b0a657183181add2394d2447f2d4c31ba))
* **web-forms:** 收窄相邻问题预取范围并接入队列取消 ([de29e55](https://github.com/jiwangjie/littleGrid/commit/de29e5514f4e9abfd0f77457eda1795022ade8f2))
* **web-shared:** 改为前景让路与低优先级串行图片预取 ([31155f2](https://github.com/jiwangjie/littleGrid/commit/31155f28f702fbdad4236ce54ad977ca851c9488))


### 重构

* **web-reports:** 每日进度明细表接入完整版 violet DataTable ([02b5f7a](https://github.com/jiwangjie/littleGrid/commit/02b5f7ace0362f59553f59977e5d6fd8d0452c3e))
* **web-ui:** 公共弹窗、下拉与拍照上传切换为 HeroUI 组件 ([7bd1301](https://github.com/jiwangjie/littleGrid/commit/7bd1301d97b962b6b759a3b3c3bbcf0efa1ecfd3))
* **web:** 全量滚动容器统一接入 ScrollArea 组件 ([86349e9](https://github.com/jiwangjie/littleGrid/commit/86349e9f77091a31b586fb38165231031009a5ce))
* **web:** 重构移动端统一表单体验并全量接入 HeroUI 组件 ([26ab3b3](https://github.com/jiwangjie/littleGrid/commit/26ab3b3c78988301e2a7f4e3400a2c9927c30350))

## [0.4.0](https://github.com/VOD-Studio/litegrid/compare/v0.3.0...v0.4.0) (2026-12-10)


### 新增

* **api-export:** 跨表单全局导出支持责任人与未指派筛选 ([0cb97ff](https://github.com/VOD-Studio/litegrid/commit/0cb97ff65d01793da0eea6d494de963e70191ddc))
* **export:** 按 UED 重构统一导出抽屉并补齐跨表单责任人与未指派筛选 ([17595da](https://github.com/VOD-Studio/litegrid/commit/17595da0931895e2911d96df95734d1acea7a0a1))
* **web-forms:** 按 UED 重构统一导出抽屉并接入工作台与每日进度页 ([22303f2](https://github.com/VOD-Studio/litegrid/commit/22303f28f8295c98673e0c64c203ec6f0981c27b))


### 修复

* **web-shared:** Sheet 改用 width 属性控制宽度避免类名覆盖冲突 ([c5fb29f](https://github.com/VOD-Studio/litegrid/commit/c5fb29f330c552a2d2a02f2d1fd4a746113ef9e4))

## [0.3.0](https://github.com/VOD-Studio/litegrid/compare/v0.2.0...v0.3.0) (2026-12-09)


### 新增

* **api:** 新增整改复核确认与跨表单待复核队列 ([a925a7a](https://github.com/VOD-Studio/litegrid/commit/a925a7a9e50e14b0d09df63dbf2b30f85ba8ec8f))
* **api:** 新增整改期限与超期时效统计 ([5af24d4](https://github.com/VOD-Studio/litegrid/commit/5af24d4dbc8e874467567aa8576aae085ec53c1b))
* **web-admin:** 新增跨表单待复核页 ([4e8e35a](https://github.com/VOD-Studio/litegrid/commit/4e8e35a3a891ca24abffa85a5999cb4974c26484))
* **web-forms:** 工作台支持复核确认、整改期限与延期 ([ce08146](https://github.com/VOD-Studio/litegrid/commit/ce081465db5c500f06b52f6d38854e2ba2516f74))
* **web-form:** 新增复核与期限接口钩子和驳回原因组件 ([fc5dd33](https://github.com/VOD-Studio/litegrid/commit/fc5dd33dd67817aa2bb52d89f82c2b9f47447a20))
* **web-form:** 补充复核与期限字段并新增期限标记 ([d41d1f7](https://github.com/VOD-Studio/litegrid/commit/d41d1f7ede560a71790ad761d887ca36bbbb7e42))
* **web-public:** 整改清单显示整改期限 ([c631b25](https://github.com/VOD-Studio/litegrid/commit/c631b25a9a378da1fb9c5ea42f1cae241c5fc8d0))
* **web-reports:** 每日进度改用范围选择器并新增超期与时效 ([40ad10f](https://github.com/VOD-Studio/litegrid/commit/40ad10fd5de4ad2a82ae749e9ff330203cdc5df3))
* **web-reports:** 每日进度页与图表按 UED 重构并新增导出抽屉 ([0caf205](https://github.com/VOD-Studio/litegrid/commit/0caf20501e22c55d2a8321b7b473bb98ad792706))
* **web-shared:** 完整移植 violet DataTable 组件族与分页 Hook ([e416c0c](https://github.com/VOD-Studio/litegrid/commit/e416c0c710fbcbaa34b6a2bdeb8df30e81912ba6))
* **web-shared:** 换成钴蓝配色与无衬线排版 ([df9289f](https://github.com/VOD-Studio/litegrid/commit/df9289ff8e7063bcf48bdb3550fd5d2a3b8faa21))
* **web-shared:** 新增 violet 风格 DataTable 并固定日期触发器宽度 ([62d45d7](https://github.com/VOD-Studio/litegrid/commit/62d45d7e373e2d5769a4805e7fce32894d79fdb2))
* **web-shared:** 新增列表悬停滑块、滚动区域与日期范围选择器 ([2b91b9a](https://github.com/VOD-Studio/litegrid/commit/2b91b9a6b31512d7537292067fd93c8d0384d3aa))
* **web-shared:** 新增统一的页面与局部加载组件 ([03331c6](https://github.com/VOD-Studio/litegrid/commit/03331c62b8cb3697554a9ee0887d40a2ce2aa79c))
* **web-shared:** 灯箱支持分组与前后对比，图片渐进加载 ([aa55fee](https://github.com/VOD-Studio/litegrid/commit/aa55fee2f256a5e3aaa22d67fdb53065c5543ba7))
* **web:** 灯箱对齐 violet 视觉与动效，重构表单工作台进度与每日进度页 ([c87d46c](https://github.com/VOD-Studio/litegrid/commit/c87d46c7cb5adbef07455e68b2874a7ad6bd4ed6))
* **web:** 页面与列表加载改用进度条和骨架屏 ([254062b](https://github.com/VOD-Studio/litegrid/commit/254062b2646d0c82ae8a2f0c3d611d48c6edaaba))
* 待复核与整改期限，钴蓝配色与统一灯箱加载 ([984c36f](https://github.com/VOD-Studio/litegrid/commit/984c36f39f0bf9e64291ca14edb7ea6c98d8627d))


### 修复

* **web-forms:** 工作台拆分进度与动态页并修复期限异常 ([90757f8](https://github.com/VOD-Studio/litegrid/commit/90757f8672d6cd65b187a18569593e92272b19c0))
* **web-reports:** 增大图表画布高度并默认按完整日期范围展示数据 ([a1fd82c](https://github.com/VOD-Studio/litegrid/commit/a1fd82c766b902390a625e6def8e6301a519a3fd))
* **web-reports:** 统一图表定高对齐设计稿并用 DataTable 重构明细表 ([54aaf8c](https://github.com/VOD-Studio/litegrid/commit/54aaf8cec5fd751b581c514ecf23cd236edc8fce))
* **web-shared:** 分段切换无匹配值时隐藏滑块 ([69fe168](https://github.com/VOD-Studio/litegrid/commit/69fe168916afea233d6d9b6a533bdeb4fc418902))
* **web-shared:** 将悬停滑块与滚动区样式迁入组件层并补齐共享滚动封装 ([f1eaf43](https://github.com/VOD-Studio/litegrid/commit/f1eaf430fcef808ee2853eb57354b88720a3c659))
* **web-shared:** 消除 DataTable 合计行顶部双边框与圆角镂空 ([1049b06](https://github.com/VOD-Studio/litegrid/commit/1049b067933225cf981bc91868cc85df1bbfdb32))
* **web-shared:** 灯箱样式与交互对齐 violet ([a0b83d2](https://github.com/VOD-Studio/litegrid/commit/a0b83d2dd8d7dc5f2b3e2c3cfbfd7d96f2f5aa33))
* **web-shared:** 补齐灯箱开合与切图动效并统一正圆按钮和图标线宽 ([5b0ab71](https://github.com/VOD-Studio/litegrid/commit/5b0ab71f3a6eaf9cc4d208707ce3ea7595909070))
* **web-shared:** 说明提示改用浮层渲染避免被裁切 ([380529d](https://github.com/VOD-Studio/litegrid/commit/380529dfe6617ba9ffdf3e3d7f370683e7704065))
* **web:** 修复工作台滚动失效、统一 ScrollArea 并优化媒体缓存与预取 ([f2b2f80](https://github.com/VOD-Studio/litegrid/commit/f2b2f80540de87251c6c9265b692d9005b44347c))


### 性能优化

* **api-media:** 补齐媒体接口强缓存与长度协商响应头 ([2359ab0](https://github.com/VOD-Studio/litegrid/commit/2359ab0b0a657183181add2394d2447f2d4c31ba))
* **web-forms:** 收窄相邻问题预取范围并接入队列取消 ([de29e55](https://github.com/VOD-Studio/litegrid/commit/de29e5514f4e9abfd0f77457eda1795022ade8f2))
* **web-shared:** 改为前景让路与低优先级串行图片预取 ([31155f2](https://github.com/VOD-Studio/litegrid/commit/31155f28f702fbdad4236ce54ad977ca851c9488))


### 重构

* **web-reports:** 每日进度明细表接入完整版 violet DataTable ([02b5f7a](https://github.com/VOD-Studio/litegrid/commit/02b5f7ace0362f59553f59977e5d6fd8d0452c3e))
* **web:** 全量滚动容器统一接入 ScrollArea 组件 ([86349e9](https://github.com/VOD-Studio/litegrid/commit/86349e9f77091a31b586fb38165231031009a5ce))

## [0.2.0](https://github.com/VOD-Studio/litegrid/compare/v0.1.0...v0.2.0) (2026-12-09)


### 新增

* **api:** 补齐责任人进度占比报表与导出全量修复 ([d075f73](https://github.com/VOD-Studio/litegrid/commit/d075f73f3a96bb3d48796e2708da29d4747fa8b3))
* **web-admin:** 改为无边框侧栏与纸面工作区 ([77226d5](https://github.com/VOD-Studio/litegrid/commit/77226d5b33c25640d1bc4ee9527f48d00066d19b))
* **web-admin:** 账号页与问题编辑弹窗统一新配色 ([09ec972](https://github.com/VOD-Studio/litegrid/commit/09ec9720dff89dbc2ef649c5b24465e552b6278a))
* **web-admin:** 重做表单列表为分组轻量行 ([ade5969](https://github.com/VOD-Studio/litegrid/commit/ade5969543dfc009f5ba06d496e23316c2f5f094))
* **web-auth:** 重做登录页 ([fa9e8b7](https://github.com/VOD-Studio/litegrid/commit/fa9e8b76f4f8ce496adf4cf53a07fc8465ed33c9))
* **web-forms:** 新增逐条指派的添加问题抽屉 ([2a7ea57](https://github.com/VOD-Studio/litegrid/commit/2a7ea57572857ef5aef9445a53545cb80ba527f3))
* **web-forms:** 用一页式表单编辑取代四步向导 ([31dd878](https://github.com/VOD-Studio/litegrid/commit/31dd878e9832dac7e2deb0d569e7b6f3d6656ec4))
* **web-forms:** 重做表单工作台与侧滑复核 ([18a61c8](https://github.com/VOD-Studio/litegrid/commit/18a61c802ddbb7d4d87e182a792ba755d6343ae6))
* **web-public:** 重做分享填报页为逐项提交 ([252cb1b](https://github.com/VOD-Studio/litegrid/commit/252cb1bb46af53555840240e6df61d65fb316716))
* **web-reports:** 升级 Recharts 进度图表工作台与导出交互 ([3a749df](https://github.com/VOD-Studio/litegrid/commit/3a749dffa26e81295a2dd8ddc44cee1c7e1a7cbd))
* **web-reports:** 报表页改用 Claude 色彩与排版式汇总 ([3164f0e](https://github.com/VOD-Studio/litegrid/commit/3164f0edf365853dd1d9e8f821c0d414397aa464))
* **web-shared:** 引入 Claude 色彩主题与基础交互组件 ([5d3f954](https://github.com/VOD-Studio/litegrid/commit/5d3f95447114d24d0956c5d8e12f747c2eea6b37))
* **web-shared:** 引入 recharts 并扩展进度报表类型 ([2564571](https://github.com/VOD-Studio/litegrid/commit/2564571cdeabcfa19fe60d6f73eeb3bc3cc17d32))
* **web-shared:** 统一 HeroUI 按钮卡片与上传格子外形 ([529122a](https://github.com/VOD-Studio/litegrid/commit/529122a524267e5c2fb216f4e799553b4f71ad42))
* **web:** 界面与流程重设计并补齐进度占比报表 ([1fac33b](https://github.com/VOD-Studio/litegrid/commit/1fac33bc69b9d5045999ca0e99f91ae5e7049498))
* **web:** 界面与流程重设计并补齐进度占比报表 ([#22](https://github.com/VOD-Studio/litegrid/issues/22)) ([1fac33b](https://github.com/VOD-Studio/litegrid/commit/1fac33bc69b9d5045999ca0e99f91ae5e7049498))
