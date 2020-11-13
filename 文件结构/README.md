<!-- toc -->
# 文件结构
## 项目结构
![avatar](./imges/projectStructure.png)
### src
主目录
#### api
相关接口配置
1. core 核心接口目录（如无必要，请勿调整）
1. sharing.ts 通用字典数据
1. 其他 具体业务

#### assets
资源文件目录
1. images 图片资源目录
1. sass sass相关
    1. all.scss 全局css
    1. mixin.scss sass方法
    1. var.scss sass变量

#### components
自定义组件目录

#### init
初始化设置相关（如无必要，请勿调整）

#### layout
导航容器（如无必要，请勿调整）

#### mixin
mixin类（如无必要，请勿调整）

#### router
路由配置

#### store
vuex store目录
1. core 核心模块（如无必要，请勿调整）
1. sharing 通用字典
1. uplist 需更新列表全局配置
1. 其他 具体业务

#### utils
工具目录
1. data ajax相关
    1. proxy.ts 列表数据代理相关配置
    1. request.ts axios二次封装

1. proxy 数据代理模块
1. store 数据相关
    1. cache.ts 数据缓存
    1. cookies.ts  cookies
    1. db.ts  localStorage
1. Annotate.ts 注解实现
1. index.ts 常用工具类
1. Message.ts 遮罩与提示帮助类
1. tableColumn.ts 表格操作类（暂未使用）
1. valid.ts 通用校验规则

#### views
视图目录

#### App.vue
入口视图

#### main.ts
入口文件

#### setting.ts
导航配置（如无必要，请勿调整）

#### 其他
其他配置（如无必要，请勿调整）

### .env.dev
本地开发配置
### .env.test
测试环境配置
### .env.prod
生成环境配置
### .eslintrc.js
代码校验规则配置
### vue.config.js
vue 相关配置
### 其他文件
Vue CLI 自动生成

### 文件结构命名规则
1. 文件结构
参考java包结构，以目录名加文件名称作为视图名称。
    1. 目录名用做区分具体业务
        如日志管理模块中有登录日志模块与操作日志模块。
        1. 视图
        在view目录中新建log目录，在下面新建operate与login目录，里面分别存放对应的交互页面。
        1. api 
        在api目录中新建log目录，在下面新建operate.ts与login.ts文件，里面分别存放对应的接口配置。
        1. store
        在store目录中新建log目录，在下面新建operate与login目录，里面分别存放对应的store配置。
    1. 文件名用做区分具体交互业务
        如用户管理模块有列表，新增/编辑以及查看详情页面。按上述规则先在view、api、store目录下建立对应的user目录与文件。
        1. 列表
        在对应view目录下新建Grid.vue
        1. 新增/编辑
        在对应view目录下新建Edit.vue
        1. 详情
        在对应view目录下新建Info.vue
    如例所示，依次类推
1. 方法与类名命名规则
    以用户管理模块为例
    1. 视图
        1. 类名 
        以目录名加文件名称作为视图名称，如：UserGrid
        多级目录如操作日志模块： LogOperateGrid
        1. 方法名
            方法命名一律以交互业务为名称
            1. 请求数据方法,如
                1. 获取列表 getList
                1. 获取树形数据 getTree
                1. 获取详情 getInfo
                1. 新增 itemAdd
                1. 编辑 itemEdit
                1. 删除 itemDel
                1. 导出表格 exportExcel
                1. 导入表格 importExcel
            如果同页面存在多个相同交互业务接口，后续接口加具体业务名称区分，如获取用户树为getUserTree
            1. 具体事件方法
            驼峰命名法，on+交互业务+事件名称 例如点击新增按钮 onAddClick，如果存在相同交互业务+事件名称则加具体业务名称区分，如新增用户为onUserAddClick
    1. api
        1. 方法名
        方法命名一律以交互业务为名称，如
            1. 列表 list
            1. 树形数据 tree
            1. 详情 info
            1. 新增 add
            1. 编辑 edit
            1. 删除 del
            1. 导出表格 exportExcel
            1. 导入表格 importExcel
    1. store
        同api规则