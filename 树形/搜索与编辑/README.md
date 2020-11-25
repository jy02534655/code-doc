<!-- toc -->
# 树形列表
以系统管理模块排查审核配置树形列表为例
## api
``` js
// 排查审核配置
import { ajax, getJson } from '@/utils/data/request'
export function tree() {
    // 模拟数据
    return getJson([{
        // 主键
        id: 1,
        // 状态，可编辑字段
        is: 1,
        // 父id,第一级的父id为0
        parentid: 0,
        name: '中国人影中心',
        quyu: '中国',
        user: "xxx",
        time: '2020年11月4日18:12:44'
    },
    { id: 2, name: '北京市人影办', quyu: '北京', is: 1, user: "xxx", time: '2020年11月4日18:12:44', parentid: 1 },
    { id: 3, name: '天津市人影办', quyu: '天津', is: 0, user: "xxx", time: '2020年11月4日18:12:44', parentid: 1 }]);
}
// 改变状态
export function change(params: any) {
    // 假接口
    return ajax(`base-data/sysDictonary/findAll`, params, {
        // 请求成功后弹窗提示
        isSuccessToast: true
    })
}
```

## store
action.ts
``` js
import { tree, change } from '@/api/system/review';
import store from "@/utils/store/cache"
export const actions = {
    // 不直接返回数据，而是把数据缓存到vuex-state中
    // 再通过vuex-mutations处理数据
    // 最后用vuex-getter获取数据
    // context 固定写法
    // 'tree' vuex-state中存储名称
    // tree 请求数据方法
    // null 默认为空 请求数据参数 这里没有参数
    // mutationName: 'tree' 默认为set
    //   指定vuex-mutations中那个方法来处理数据
    // isReLoad: isReLoad 默认否
    //   是否清空vuex-state缓存刷新数据
    async tree(context: any, isReLoad = false) {
        store.loadCacheDataByFun(context, 'tree', tree, null, {
            mutationName: 'tree',
            isReLoad: isReLoad
        });
    },
    // 改变状态
    async change(context: any, params: any) {
        return change(params);
    }
}

```

getter.ts
```js
import { GetterTree } from 'vuex'
export const getters: GetterTree<any, any> = {
    // 树形数据
    tree(state) {
        return state.tree;
    }
}
```
mutations.ts
```js
import { MutationTree } from 'vuex'
// 处理树形数据输入常用方法，这里直接写成通用方法
// 具体逻辑和基础树形mutations一致
import { tree } from "@/store/utils/mutations";
export const mutations: MutationTree<any> = {
    tree
}
```
state.ts
```js
// 树形数据
const tree: any = [];
export default {
    tree
}
```
index.ts
<font color="red">注意需要在store/index.ts中注册这个模块</font>
``` js
import { Module } from 'vuex'
import { getters } from './getter'
import { actions } from './action'
import { mutations } from './mutations'
import state from './state'
// 参考java包结构，以目录名称作为类名
export const systemReview: Module<any, any> = {
    namespaced: true,
    state,
    getters,
    actions,
    mutations
}
export default systemReview
```

## 视图
Home.vue
``` html
<template>
    <!-- 直接复制html代码即可 -->
    <div class="container-grid">
        <!-- 自定义列表查询头
            源码位于components/header/search
            ref="searchHeader" 必须（请勿修改）
            :valueTransform="enquiryData.valueTransform" 如果存在cascader和DatePicker需要配置
            :rule="enquiryData.inputs" 表单配置-必须（请勿修改）
            :btnsData="permissionsData" 权限数据配置-必须（请勿修改）
            :searchBtn="enquiryData.searchBtn" 查询按钮配置-必须（请勿修改）
            @search='onQueryTreeClick' 查询事件监听处理-必须（请勿修改）
            这里直接在本地过滤数据
        -->
        <zb-header-search
            ref="searchHeader"
            :valueTransform="enquiryData.valueTransform"
            :rule="enquiryData.inputs"
            :btns="enquiryData.btns"
            :btnsData="permissionsData"
            :searchBtn="enquiryData.searchBtn"
            @search='onQueryTreeClick'
        ></zb-header-search>
        <!-- 树形列表
            ref="xTree"  必须（请勿修改）
            row-id="id" 数据唯一主键
            v-bind="gridConfig" 列表配置-必须（请勿修改）
            :data="tableList.data" 列表数据源-必须（请勿修改）
            :tree-config="treeConfig" 树形配置-必须（请勿修改）
            :columns="tableList.column" 列表字段配置-必须（请勿修改）
            :rowClassName="tableList.formatRowClass" 处理行样式的方法（如无必要请勿修改）
        -->
        <vxe-grid
            ref="xTree"
            row-id="id"
            v-bind="gridConfig"
            :data="tableList.data"
            :tree-config="treeConfig"
            :columns="tableList.column"
            :rowClassName="tableList.formatRowClass"
        >
            <!-- 自定义编辑模板
            更多编辑实例查看https://xuliangzhan_admin.gitee.io/vxe-table/#/table/grid/edit
            v-slot:operation="{ row }"  必须 对应 是否审核slots配置
        -->
            <template v-slot:operation="{ row }">
                <!-- 可编辑的radio组
                    v-model="row.is" 绑定值
                    @change="onIsChange(row,$event)" 监听事件
                 -->
                <el-radio-group
                    v-model="row.is"
                    @change="onIsChange(row,$event)"
                >
                    <!-- 具体可选值 -->
                    <el-radio :label="1">是</el-radio>
                    <el-radio :label="0">否</el-radio>
                </el-radio-group>
            </template>
        </vxe-grid>
    </div>
</template>
```
``` js
<script lang="ts">
import { Component, Vue } from "vue-property-decorator";
import { Action, Getter } from "vuex-class";
// 用于控制树形列表的mixin类
import { mixinTree } from "@/mixin/Tree";
// 用于控制权限的mixin类
import { mixinAccess } from "@/mixin/Access";
@Component({
    name: "SystemReviewHome",
    mixins: [mixinTree, mixinAccess]
})
export default class SystemReviewHome extends Vue {
    // 获取数据方法
    @Action("systemReview/tree") getTree: any;
    // 数据源-存储于vuex-getter中的数据
    @Getter("systemReview/tree") treeData: any;
    // 改变是否审核状态的方法
    @Action("systemReview/change") changeStatus: any;

    // 搜索条件单位获取数据方法
    @Action("systemUnit/tree") getUnitTree: any;
    // 搜索条件单位数据源-存储于vuex-getter中的数据
    @Getter("systemUnit/all") unitTreeData: any;

    // 查询头下拉数据配置
    headerSelectList: any = [
        {
            // 请求数据方法-对应@Action("systemUnit/tree") getUnitTree: any;
            funNmae: "getUnitTree",
            // 数据源-对应@Getter("systemUnit/all") unitTreeData: any;
            dataName: "unitTreeData",
            // 字段名称-对应enquiryData配置中的field: "id"
            keyName: "id"
            // 如果是级联cascader组件 需配置
            // isCascader:true
            // 级联高级用法可参考http://www.form-create.com/v2/element-ui/components/cascader.html
        }
    ];

    // 查询头配置
    enquiryData: any = {
        // 查询按钮配置
        searchBtn: {
            // 结合mixinAccess管理查询权限
            // 页面权限配置有query即可使用
            condition: ["query"]
        },
        /**
         * 表单配置
         * 表单创建基于 http://www.form-create.com/v2/guide/
         * 可用组件基于 http://www.form-create.com/v2/element-ui/
         */
        inputs: [
            {
                type: "select",
                field: "id",
                title: "单位",
                props: {
                    filterable: true
                }
            },
            {
                type: "select",
                field: "is",
                title: "是否审核",
                options: [
                    { value: 1, label: "是" },
                    { value: 0, label: "否" }
                ]
            }
        ]
    };

    // 列表配置
    tableList: any = {
        /**
         * 字段配置
         * 列表组件基于 https://xuliangzhan_admin.gitee.io/vxe-table/#/table/start/install
         * column配置api https://xuliangzhan_admin.gitee.io/vxe-table/v3/#/grid/api
         */
        column: [
            { width: 70, type: "seq", title: "序号" },
            {
                field: "name",
                title: "单位名称",
                treeNode: true,
                headerAlign: "center",
                align: "left",
                minWidth: 150
            },
            {
                field: "quyu",
                title: "所属区域",
                minWidth: 150
            },
            {
                field: "is",
                title: "是否审核",
                minWidth: 150,
                slots: { default: "operation" }
            },
            { field: "user", title: "处理人", minWidth: 150 },
            { field: "time", title: "处理时间", minWidth: 150 }
        ]
        // 因为是树形数据，数据储存在vuex-getter中，所以无需配置代理mixinTree已经处理好相关逻辑
    };

    // 改变状态
    // 失败后回滚数据
    onIsChange(row: any, is: any) {
        console.log(row, is);
        const me = this as any;
        // 请求改变状态
        me.changeStatus()
            .then(() => {
                // 成功一般不做处理
            })
            .catch(() => {
                // 失败需要回滚数据
            });
    }
}
</script>
```

## 最终效果
![avatar](./imges/tree.png)