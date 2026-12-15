# 基于SpringBoot+Vue的宠物之家管理系统设计与实现

**项目编号** `A-116`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-116，基于SpringBoot+Vue的宠物之家管理系统设计与实现」。具体材料以回复为准。

## 项目简介

为管理员提供角色、用户、订单、预约、员工、宠物等后台管理能力，保证基础数据可维护、业务记录可追溯。

为普通用户提供角色、用户、订单、预约、员工等前台功能，覆盖从进入到办结的完整链路。

**功能范围覆盖**　宠物档案、服务项目维护、在线预约、预约确认生成订单、模拟支付、健康记录。

随着养宠人群持续增长，宠物之家（涵盖宠物寄养、美容、医疗、训练等服务的机构）面临宠物信息、服务流程、用户订单及员工调度等多维度管理挑战。传统人工管理方式易导致信息混乱、效率低下，亟需数字化系统支撑日常运营。

#### 适用角色

- **管理员**　系统最高权限，负责全局监管、用户管理、数据维护、统计分析。
- **普通用户**　注册登录后使用系统的核心业务功能。

#### 核心功能

- **状态驱动**　13 个字段使用枚举值表达业务状态（如 user.role、user.status、pet.gender），状态流转在服务层集中处理，前端只做展示。

- **界面采用经典后台三栏结构**　顶部栏（系统名称 + 当前用户 + 退出） + 左侧菜单（按模块折叠） + 右侧内容区（路由视图）。菜单项与路由表一一对应，登录后按角色加载。

- **展示列**　用户名 / 密码 / 昵称 / 手机号 / 邮箱 / 头像路径 / 角色: 0-管理员, 1-员工, 2-用户 / 状态: 0-禁用, 1-启用。

- **展示列**　宠物名称 / 类型: 犬/猫/其他 / 品种 / 年龄 / 性别: 0-雌, 1-雄 / 照片路径 / 主人ID / 健康状态。

- **展示列**　服务名称 / 服务描述 / 价格 / 服务时长(分钟) / 服务图片 / 状态: 0-下架, 1-上架 / 创建时间 / 更新时间。

- **展示列**　用户ID / 宠物ID / 服务项目ID / 预约时间 / 备注 / 状态: 0-待确认, 1-已确认, 2-已取消, 3-已完成 / 创建时间 / 更新时间。
- **展示列**　关联宠物ID / 检查时间 / 记录内容 / 医生/负责人 / 类型: 0-体检, 1-疫苗, 2-治疗 / 附件路径 / 创建时间 / 更新时间。

- **展示列**　订单编号 / 关联预约ID / 用户ID / 服务项目ID / 宠物ID / 订单总金额 / 支付状态: 0-未支付, 1-已支付, 2-已退款 / 支付时间。

- **布局**　管理端固定侧边栏 + 自适应内容区。小程序单列纵向滚动，底部 tabBar 不超过 5 项。

该模块的接口由框架路由直接映射到处理函数，核心逻辑集中在服务端对数据表的读写与参数校验上。请求参数与返回结构遵循第 2 章 3.4 节的统一约定。

- **越权防护**　查询与修改操作均带当前登录用户 ID 作为条件，防止通过改 URL 参数访问他人数据。

**性能优化**

- **分页查询**　列表接口统一使用分页参数（pageNum / pageSize），数据库层 LIMIT，避免全表返回。
- **索引**　主键与常用查询字段（如 user、pet、service_item）建立索引，10 张表带显式索引定义。
- **静态资源**　图片统一存放于 uploads / static 目录，由服务端直接返回，避免重复读写数据库。

#### 系统设计

请求自上而下穿过各层，返回值再自下而上封装。跨域、登录态校验等横切逻辑放在拦截器 / 中间件中统一处理，避免在每个接口里重复编写。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-116/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-116/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-116/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-116/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-116/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-116/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-116/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-116/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-116/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-116/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-116/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-116/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-116/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-116/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-116/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-116/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-116/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-116/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-116/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-116/10.jpg)

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
