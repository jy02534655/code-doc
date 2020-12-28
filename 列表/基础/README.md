<!-- toc -->
# 列表
以日志管理模块操作日志列表为例
## api
``` js
import {
   ajaxBack
} from '@/utils/data/request'

export function list(params: any) {
    // 因为使用了数据代理，所有列表请求必须使用ajaxBack
    return ajaxBack({
        // 接口地址
        url: "base-data/sysOperLog/selectPage",
        // 提交模式
        method: "post",
        // 参数
        data: params
    })
}
```

## store
action.ts
``` js
import {
    list
} from '@/api/log/Operate';
export const actions = {
    // 列表
    async list(context: any, params: any) {
        return list(params);
    }
}
```
index.ts
<font color="red">注意需要在store/index.ts中注册这个模块</font>
``` js
import { Module } from 'vuex'
import { actions } from './action'

// 参考java包结构，以目录名称作为类名
export const logOperate: Module<any, any> = {
    namespaced: true,
    actions
}
export default logOperate
```
## 视图
Grid.vue
``` html
<template>
    <!-- 直接复制html代码即可 -->
    <div class="container-grid bv">
        <!-- 自定义列表查询头
            源码位于components/header/search
            ref="searchHeader" 必须（请勿修改）
            :valueTransform="enquiryData.valueTransform" 如果存在cascader和DatePicker需要配置
            :rule="enquiryData.inputs" 表单配置-必须（请勿修改）
            :btnsData="permissionsData" 权限数据配置-必须（请勿修改）
            :searchBtn="enquiryData.searchBtn" 查询按钮配置-必须（请勿修改）
            @search='onQueryClick' 查询事件监听-必须（请勿修改）
        -->
        <zb-header-search
            ref="searchHeader"
            :valueTransform="enquiryData.valueTransform"
            :rule="enquiryData.inputs"
            :btns="enquiryData.btns"
            :btnsData="permissionsData"
            :searchBtn="enquiryData.searchBtn"
            @search='onQueryClick'
        ></zb-header-search>
        <div class="b1">
            <!-- 列表
                ref="xTable"  必须（请勿修改）
                v-bind="gridConfig" 列表配置-必须（请勿修改）
                :data="tableList.data" 列表数据源-必须（请勿修改）
                :columns="tableList.column" 列表字段配置-必须（请勿修改）
                @sort-change="onSortChange" 监听排序事件-如需根据字段排序则需要配置
            -->
            <vxe-grid
                ref="xTable"
                v-bind="gridConfig"
                :data="tableList.data"
                :columns="tableList.column"
                @sort-change="onSortChange"
            >
            </vxe-grid>
        </div>
        <!-- 分页组件，可删除 -->
        <div class="pagination-el bh bend">
            <!--
                layout="total, sizes, prev, pager, next, jumper" 组件布局，子组件名用逗号分隔
                :current-page="tableList.pagination.curr" 当前页数-必须（请勿修改）
                :page-sizes="gridConfig.pageSizes" 每页显示个数选择器的选项设置-必须（请勿修改）
                :page-size="tableList.pagination.limit" 每页显示条目个数-必须（请勿修改）
                :total="tableList.pagination.total" 总条目数-必须（请勿修改）
                @size-change="onSizeChange" pageSize 改变时会触发-必须（请勿修改）
                @current-change="onCurrentChange" currentPage 改变时会触发-必须（请勿修改）
                 :current-page="tableList.pagination.curr"
              -->
            <el-pagination
                layout="total, sizes, prev, pager, next, jumper"
                :current-page="tableList.pagination.curr"
                :page-sizes="gridConfig.pageSizes"
                :page-size="tableList.pagination.limit"
                :total="tableList.pagination.total"
                @size-change="onSizeChange"
                @current-change="onCurrentChange"
            ></el-pagination>
        </div>
    </div>
</template>
```
``` js
<script lang="ts">
import { Component, Vue } from "vue-property-decorator";
import { Action } from "vuex-class";
// 用于控制权限的mixin类
import { mixinAccess } from "@/mixin/Access";
// 用于展示列表的mixin类
import { mixinGridStore } from "@/mixin/grid/Store";
// 用于控制列表查询头的mixin类（依赖mixinGridStore）
import { mixinGridHeader } from "@/mixin/grid/Header";
@Component({
    name: "LogOperateGrid",
    mixins: [mixinAccess, mixinGridStore, mixinGridHeader]
})
export default class LogOperateGrid extends Vue {
    // 请求列表数据方法
    @Action("logOperate/list") getList: any;
    // 查询头配置
    enquiryData: any = {
        // 查询按钮配置
        searchBtn: {
            // 结合mixinAccess管理查询权限
            // 页面权限配置有query即可使用
            condition: ["query"]
        },
        /**
         * 提交数据处理配置
         * 可以用于cascader和DatePicker，将其数组数据转为对应的字段数据
         * field对应field配置
         * fields 按照组件输出顺序[value1,value2]对应的提交字段名称
         * isLast 是否只提交fields中最后一个有效值，默认否
         *
            valueTransform: [
                {
                    field: "section_day",
                    // 对应DatePicker时间范围组件
                    fields: ["startDate", "endDate"]
                },
                {
                    field: "add",
                    // 对应cascader级联组件 如省市县级联
                    fields: ["province", "mayor", "county"]
                },
                {
                    field: "add",
                    isLast: true,
                    // 对应cascader级联组件 如省市县级联
                    // 如果选中省级就只提交province1
                    // 如果选中市就只提交mayor1
                    // 如果选中区就只提交county1
                    fields: ["province1", "mayor1", "county1"]
                }
            ]
            * 表单数据{section_day:[value1,value2],add:["add1", "add2", "add3"]}会转换为
            * {startDate:value1,endDate:value2,province:'add1',mayor:'add2',county:'add3'}
        **/
        valueTransform: [
            {
                field: "opertime",
                fields: ["opertime@ge", "opertime@le"]
            }
        ],
        /**
         * 表单配置
         * 表单创建基于 http://www.form-create.com/v2/guide/
         * 可用组件基于 http://www.form-create.com/v2/element-ui/
         */
        inputs: [
            { type: "input", field: "username@like", title: "用户名" },
            { type: "input", field: "clientip@like", title: "操作ip" },
            { type: "input", field: "module@like", title: "模块名" },
            {
                type: "DatePicker",
                field: "opertime",
                title: "起止时间",
                props: {
                    type: "daterange",
                    format: "yyyy-MM-dd",
                    placeholder: "起始时间"
                }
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
            // sortable: true 支持排序
            { title: "用户名", field: "username",sortable: true, minWidth: 300 },
            { title: "操作IP", field: "clientip",sortable: true, minWidth: 150 },
            { title: "模块名", minWidth: 150,sortable: true, field: "module" },
            { title: "操作信息", minWidth: 150, field: "opermsg" },
            { title: "操作时间", minWidth: 300,sortable: true, field: "opertime" }
        ],
        /**
         * 代理配置，用于加载数据
         * 用法参考 https://www.npmjs.com/package/ux-data-proxy
         * 常用配置
         * autoLoad(boole) 初始化后是否自动加载数据
         * disposeItem(function(item){item.a='123'}) 处理单个数据对象的函数
         * defaultParams(object) 默认参数,默认参数会被相同名称新参数覆盖，此参数传递到请求数据函数
         */
        proxy: {
            // 请求数据方法
            requestFun: (this as any).getList
        }
    };
}
</script>
```
## 最终效果
![avatar](./imges/grid.png)