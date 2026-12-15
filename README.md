# 基于SpringBoot+微信小程序的社区团购拼单系统设计与实现

**项目编号** `A-238`  
**技术栈** SpringBoot

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-238，基于SpringBoot+微信小程序的社区团购拼单系统设计与实现」。具体材料以回复为准。

## 项目简介

基于SpringBoot与WebSocket的社区团购拼单系统，采用前后端分离架构。后端基于SpringBoot+MyBatis构建RESTful API与WebSocket服务，前端管理后台使用Vue3+Element Plus，用户端使用微信小程序（原生语法）。核心特色是通过WebSocket实现实时拼单状态同步、即时成团通知等功能。

#### 适用角色

- **系统管理员**　管理整个平台，包括用户管理、商品管理、订单管理、数据统计、系统配置等。
- **团长**　管理自提点、处理订单、发起团购活动、管理货物、查看统计数据。
- **用户（小程序端）**　浏览商品、参与拼单、下单购买、选择自提点、查看订单、评价商品。
- 菜单根据角色权限动态获取。

#### 核心功能

菜单管理选项在菜单管理和分配菜单中隐藏。

搜索用户（按用户名、手机号、角色等）。

**个人信息管理**

修改个人信息（昵称、手机号等）。上传/修改头像（头像上传后右上角同步显示）。

**商品管理**

- **商品信息**　名称、分类、价格、团购价、库存、主图、详情图、描述、规格、单位。
- 商品图片上传（支持多图，使用图片上传组件）。
- 搜索商品（按名称、分类、状态等筛选）。

**团购活动管理**

- **创建团购活动**　选择商品、设置团购价、最低成团人数、活动开始/结束时间、活动描述。
- **活动状态管理**　未开始、进行中、已成团、已结束、已取消。
- 查看活动参与人数、拼单进度。

**订单管理**

- 订单列表（分页），支持多条件搜索（订单号、用户、状态、时间范围）。
- **订单状态流转**　待付款→待成团→待发货→待自提→已完成/已取消/已退款。
- 创建订单（选择自提点、确认信息）。
- **我的订单列表（按状态分类**　全部、待付款、待成团、待自提、已完成）。

**自提点管理**

- 自提点的增删改查（分页列表）。
- **自提点信息**　名称、地址、经纬度、联系人、联系电话、营业时间、图片。
- 自提点图片上传（使用图片上传组件）。

评价搜索（按商品、用户、评分等）。

**数据统计模块（后台首页）**

- **图表1**　今日/本周/本月订单量趋势（折线图）。
- **图表2**　商品销售排行TOP10（柱状图）。
- **图表3**　各分类商品占比（饼图）。
- **图表4**　团购活动成团率统计（柱状图）。
- **图表5**　用户增长趋势（折线图）。
- **图表6**　各自提点订单量分布（柱状图）。
- **顶部统计卡片**　今日订单数、今日销售额、活跃用户数、进行中的团购活动数。

查看自提点的订单列表（分页）。

商品详情（图片轮播、价格、团购价、描述、规格）。

实时查看拼单进度（WebSocket实时更新）。

自提点详情（地址、营业时间、电话）。

- **展示列**　订单号 / 用户ID / 团购活动ID / 自提点ID / 订单总额 / 0待付款 1待成团 2待发货 3待自提 4已完成 5已取消 6已退款 / 支付时间 / 发货时间。

该模块的接口由框架路由直接映射到处理函数，核心逻辑集中在服务端对数据表的读写与参数校验上。请求参数与返回结构遵循第 2 章 3.4 节的统一约定。

#### 系统设计

**技术要求**

- **小程序**　微信小程序原生语法。
- **文件上传**　保存到D盘项目同名目录。

请求自上而下穿过各层，返回值再自下而上封装。跨域、登录态校验等横切逻辑放在拦截器 / 中间件中统一处理，避免在每个接口里重复编写。

## 界面截图

[![用户注册界面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-238/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-238/01.jpg)
[![商品详情界面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-238/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-238/02.jpg)

[![购物车界面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-238/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-238/03.jpg)
[![我的订单界面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-238/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-238/04.jpg)

[![团购详情界面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-238/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-238/05.jpg)
[![用户管理界面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-238/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-238/06.jpg)

[![商品信息管理界面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-238/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-238/07.jpg)
[![添加商品信息界面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-238/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-238/08.jpg)

[![团购信息管理界面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-238/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-238/09.jpg)
[![订单管理界面](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-238/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-238/10.jpg)

图片来自项目文档中的界面图。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-238」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
