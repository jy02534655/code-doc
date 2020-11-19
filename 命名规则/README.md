<!-- toc -->
# 命名规则
## 文件夹命名规则
参考java包结构，以目录名加文件名称作为视图名称。
1. 目录名用做区分具体业务
    如日志管理模块中有登录日志模块与操作日志模块。
    1. 视图
    在<font color="red">view</font>目录中新建<font color="red">log</font>目录，在下面新建<font color="red">operate</font>与<font color="red">login</font>目录，里面分别存放对应的交互页面。
    1. api 
    在<font color="red">api</font>目录中新建<font color="red">log</font>目录，在下面新建<font color="red">operate.ts</font>与<font color="red">login.ts</font>文件，里面分别存放对应的接口配置。
    1. store
    在<font color="red">store</font>目录中新建<font color="red">log</font>目录，在下面新建<font color="red">operate</font>与<font color="red">login</font>目录，里面分别存放对应的store配置。
1. 文件名用做区分具体交互业务
    如用户管理模块有列表，新增/编辑以及查看详情页面。按上述规则先在<font color="red">view</font>、<font color="red">api</font>、<font color="red">store</font>目录下建立对应的<font color="red">user</font>目录与文件。
    1. 列表
    在对应<font color="red">view</font>目录下新建<font color="red">Grid.vue</font>
    1. 新增/编辑
    在对应<font color="red">view</font>目录下新建<font color="red">Edit.vue</font>
    1. 详情
    在对应<font color="red">view</font>目录下新建<font color="red">Info.vue</font>

## 方法与类名命名规则
以用户管理模块为例
1. 视图
    1. 类名 
    以目录名加文件名称作为视图名称，<font color="red">大写开头的驼峰命名法</font>,如：<font color="red">UserGrid</font>
    多级目录如操作日志模块： <font color="red">LogOperateGrid</font>
    1. 方法名
        方法命名一律以交互业务为名称
        1. 请求数据方法,如
            1. 获取列表 <font color="red">getList</font>
            1. 获取树形数据 <font color="red">getTree</font>
            1. 获取详情 <font color="red">getInfo</font>
            1. 新增 <font color="red">itemAdd</font>
            1. 编辑 <font color="red">itemEdit</font>
            1. 删除 <font color="red">itemDel</font>
            1. 导出表格 <font color="red">exportExcel</font>
            1. 导入表格 <font color="red">importExcel</font>
        如果同页面存在多个相同交互业务接口，后续接口加具体业务名称区分，如获取用户树为<font color="red">getUserTree</font>
        1. 具体事件方法
        <font color="red">大写开头的驼峰命名法</font>，<font color="red">on</font>+<font color="red">交互业务</font>+<font color="red">事件名称</font> 例如点击新增按钮 <font color="red">onAddClick</font>，如果存在相同交互业务+事件名称则加具体业务名称区分，如新增用户为<font color="red">onUserAddClick</font>
1. api
    1. 方法名
    方法命名一律以交互业务为名称，如
        1. 列表 <font color="red">list</font>
        1. 树形数据 <font color="red">tree</font>
        1. 详情 <font color="red">info</font>
        1. 新增 <font color="red">add</font>
        1. 编辑 <font color="red">edit</font>
        1. 删除 <font color="red">del</font>
        1. 导出表格 <font color="red">exportExcel</font>
        1. 导入表格 <font color="red">importExcel</font>

如：
```js
import {
    ajax, ajaxP
} from '@/utils/data/request'
import { omit } from 'lodash'
// 树形数据
export function tree() {
    return ajax(`base-data/sysMenu/findAll`)
}
// 新建
export function add(params: any) {
    // 新增时没有id
    return ajaxP(`base-data/sysMenu/saveOrUpdate`, omit(params, 'id'), {
        // 请求成功后弹窗提示
        isSuccessToast: true
    })
}
// 修改
export function edit(params: any) {
    return ajaxP(`base-data/sysMenu/saveOrUpdate`, params, {
        // 请求成功后弹窗提示
        isSuccessToast: true
    })
}
// 删除
export function del(id: any) {
    return ajax(`base-data/sysMenu/delete`, { id }, {
        // 请求成功后弹窗提示
        isSuccessToast: true
    })
}
```
1. store
    同api规则
    
如：
```js
import { Module } from 'vuex'
import { getters } from './getter'
import { mutations } from './mutations'
import state from './state'
// 参考java包结构，以目录名称作为类名
// 小写开头的驼峰命名法
export const uplist: Module<any, any> = {
    namespaced: true,
    state,
    getters,
    mutations
}
//和上面保持一样的命名
export default uplist
```
### 路由命名规则
路由name和path必须一样和视图类名保持一致，框架用来处理缓存逻辑
``` js
export default [{
    path: '/login',
    name: "login",
    component: () => import('@/views/login.vue'),
    // 不在tab导航中显示
    // 因为调整了逻辑，这里不配置这个也不会在tab导航中显示
    hidden: true,
    meta: {
        noAuth: true
    }
},
{
    path: '/',
    name: "main",
    // 默认跳转首页
    redirect: '/index',
    component: () => import('@/layout/main/Home.vue'),
    children: [
        {
            // 刷新页面
            name: "Refresh",
            path: '/Refresh',
            // 隐藏不在tab标签中显示
            hidden: true,
            component: () => import('@/views/Refresh.vue')
        }, {
            path: 'index', 
            name: "index", 
            meta: { cache: true, title: "首页" },
            component: () => import('@/views/welcome/Home.vue')
        }, {
            // 操作日志 不需要标题，从接口读取
            // 注意name和path必须一样和视图类名保持一致
            path: 'LogOperateGrid', 
            name: "LogOperateGrid", 
            // cache: true 始终缓存视图
            meta: { cache: true },
            component: () => import('@/views/log/operate/Grid.vue')
        }, {
             // 登录日志
            path: 'LogLoginGrid', 
            name: "LogLoginGrid", 
            meta: { cache: true },
            component: () => import('@/views/log/login/Grid.vue')
        }
    ]
}]
```