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
相关配置（如无必要，请勿调整）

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