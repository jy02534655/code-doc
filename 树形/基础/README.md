<!-- toc -->
# 树形列表
以系统管理模块资源菜单树形列表为例
## api
``` js
import {
    ajax
} from '@/utils/data/request'
// 树形数据
export function tree() {
    return ajax(`base-data/sysMenu/findAll`)
}
// 删除
export function del(id: any) {
    return ajax(`base-data/sysMenu/delete`, { id }, {
        // 请求成功后弹窗提示
        isSuccessToast: true
    })
}
```

## store
action.ts
``` js
import store from "@/utils/store/cache"
import { tree, add, edit, del } from '@/api/core/purview';
export const actions = {
    // 树形数据
    async tree(context: any, isReLoad = false) {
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
        store.loadCacheDataByFun(context, 'tree', tree, null, {
            mutationName: 'tree',
            isReLoad: isReLoad
        });
    },
    // 删除
    async del(context: any, params: any) {
        return del(params);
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
    },
    // 新增/编辑菜单时选择父级菜单
    bigTree(state, getters) {
        return [
            {
                id: 0,
                name: "根节点",
                children: getters.tree
            }
        ];
    }
}
```
mutations.ts
```js
import { MutationTree } from 'vuex'
// 扁平数据与树形数据互转类
import { construct } from "@aximario/json-tree";
// 帮助类
import util from "@/utils/index";
export const mutations: MutationTree<any> = {
    // 处理树形数据
    tree(state: any, params: any) {
        // 将扁平数据转为树形数据
        const treeData = construct(params.data, {
            pid: 'parentid'
        });
        // 循环树形数据，给数据加上层级字段level（这里暂时没用到）
        // 和stripeIndex字段（用于展示时加分组样式）
        util.eachTree(treeData);
        // 储存数据
        state.tree = treeData;
    }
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
``` js
import { Module } from 'vuex'
import { getters } from './getter'
import { actions } from './action'
import { mutations } from './mutations'
import state from './state'
// 参考java包结构，以目录名称作为类名
export const purview: Module<any, any> = {
    namespaced: true,
    state,
    getters,
    actions,
    mutations
}
export default purview
```
## 视图
Home.vue
``` html
<template>
    <!-- 直接复制html代码即可 -->
    <div class="container-grid">
        <!-- 操作按钮部分 -->
        <div class="bh bend">
            <!--
                新增按钮
                v-if="permissionsData.add" 有新增权限才显示
                @click="onAddClick" 点击新增按钮触发事件（如无必要请勿修改）
                打开ref为dialogForm的表单弹窗，并标识为新增状态
                class="btn-blue" 按钮样式（如无必要请勿修改）
            -->
            <el-button
                v-if="permissionsData.add"
                @click="onAddClick"
                class="btn-blue"
            >
                <i class="el-icon-plus"></i>&ensp;新建
            </el-button>
        </div>
        <!-- 树形列表
            ref="xTable"  必须（请勿修改）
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
            <!--
                操作列
                v-slot:operation="{ row }" 对应
                column配置中的slots: { default: "operation" }
            -->
            <template v-slot:operation="{ row }">
                <template>
                    <!--
                        修改按钮
                        v-if="permissionsData.edit" 有编辑权限才显示
                        @click="showWin(true, row)"
                        true 标识为编辑状态
                        row 传递给弹窗的具体数据(这里是当前行整行数据)
                        第三个参数默认为dialogForm
                        打开ref为dialogForm的表单弹窗，并标识为编辑状态
                        class="btn-site" 按钮样式（如无必要请勿修改）
                     -->
                    <el-button
                        v-if="permissionsData.edit"
                        @click="showWin(true, row)"
                        class="btn-site"
                    >修改</el-button>
                    <!--
                        删除按钮
                        v-if="permissionsData.del && !row.children" 有删除权限并且没有下级节点才能删除
                        @click="delList(row.id)" 点击触发删除事件
                        （固定写法,如无必要请勿修改）
                        row.id 传递的参数
                        class="btn-site" 按钮样式（如无必要请勿修改）
                     -->
                    <el-button
                        v-if="permissionsData.del && !row.children"
                        @click="delList(row.id)"
                        class="btn-site"
                    >删除</el-button>
                </template>
            </template>
        </vxe-grid>
        <!--
            表单弹窗
            ref="dialogForm" 必须（多个时可定义其他名称）
            @submitSuccess="onSubmitSuccess" 提交数据成功后处理逻辑（如无必要请勿修改）
            @closeDialog="onCloseDialog" 弹窗点击关闭时处理逻辑（如无必要请勿修改）
            如果需要处理关闭弹窗后逻辑，可以定义一个beforecloseDialog方法来处理，参数为弹窗的ref名称
        -->
        <dialogForm
            ref="dialogForm"
            @submitSuccess="onSubmitSuccess"
            @closeDialog="onCloseDialog"
        ></dialogForm>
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
// 用于表单弹窗父容器的mixin类
import { mixinDialogFormParent } from "@/mixin/dialog/FormParent";
// 表单弹窗组件
import dialogForm from "./Edit.vue";
@Component({
    name: "PurviewMenuHome",
    mixins: [mixinTree, mixinAccess, mixinDialogFormParent],
    components: {
        dialogForm
    }
})
export default class PurviewMenuHome extends Vue {
    // 获取数据方法
    @Action("purview/tree") getTree: any;
    // 删除方法
    @Action("purview/del") delItem: any;
    // 数据源-存储于vuex-getter中的数据
    @Getter("purview/tree") treeData: any;

    // 树形列表配置
    tableList: any = {
        /**
         * 字段配置
         * 列表组件基于 https://xuliangzhan_admin.gitee.io/vxe-table/#/table/start/install
         * column配置api https://xuliangzhan_admin.gitee.io/vxe-table/v3/#/grid/api
         */
        column: [
            {
                field: "name",
                title: "菜单名称",
                treeNode: true,
                headerAlign: "center",
                align: "left",
                minWidth: 150
            },
            { field: "code", title: "菜单编码", minWidth: 150 },
            { field: "url", title: "菜单路径", minWidth: 150 },
            { field: "perms", title: "数据权限", minWidth: 150 },
            { field: "sort", title: "排序", width: 100 },
            {
                field: "statusText",
                className: "status-el",
                title: "菜单状态",
                minWidth: 90
            },
            {
                showOverflow: "ellipsis",
                fixed: "right",
                title: "操作",
                slots: { default: "operation" },
                headerAlign: "center",
                align: "left",
                width: 130
            }
        ],
        // 处理每行样式
        // 经过处理的树形数据处理后会有分组样式
        formatRowClass({ row }: any) {
            if (row.stripeIndex % 2 == 0) {
                return "bg-stripe";
            }
            return "";
        }
    };
}
</script>
```
编辑功能见[基础弹窗表单](../../表单/弹窗/基础/README.md)

## 最终效果
![avatar](./imges/tree.png)