# 基础示例
## 视图
```html
<template>
    <!--
        class="h_100" 高度100%
        :render="chart.render" 渲染配置
        :fieldConfig="chart.fieldConfig" 字段映射配置
        :transform="chart.transform" 数据处理方法
        :data="chart.data" 数据源
         -->
    <antvChart
        class="h_100"
        :render="chart.render"
        :fieldConfig="chart.fieldConfig"
        :transform="chart.transform"
        :data="chart.data"
    >
    </antvChart>
</template>
```
```js
<script lang="ts">
import { Component, Vue } from "vue-property-decorator";
import antvChart from "@/components/chart/antv/bar/Stack.vue";
@Component({ name: "antvBarStack", components: { antvChart } })
export default class antvBarStack extends Vue {
    chart: any = {
        // 渲染配置
        render: {
            // 度量配置
            scale: {
                // 通过fieldConfig把数据映射到了value上
                // 所以这里配置value即可
                value: {
                    // 自动调整 min、max
                    nice: true
                }
            }
        },
        // 字段映射配置
        fieldConfig: {
            label: "year"
        },
        // 数据处理方法
        transform: function (item) {
            // 转换展开后数据将type转换为中文
            item.type = item.type == "north" ? "北方" : "南方";
        },
        // 数据
        data: [
            { year: "1996", type: "north", value: 322 },
            { year: "1996", type: "south", value: 162 },
            { year: "1997", type: "north", value: 324 },
            { year: "1997", type: "south", value: 90 },
            { year: "1998", type: "north", value: 329 },
            { year: "1998", type: "south", value: 50 },
            { year: "1999", type: "north", value: 342 },
            { year: "1999", type: "south", value: 77 },
            { year: "2000", type: "north", value: 348 },
            { year: "2000", type: "south", value: 35 },
            { year: "2001", type: "north", value: 334 },
            { year: "2001", type: "south", value: -45 },
            { year: "2002", type: "north", value: 325 },
            { year: "2002", type: "south", value: -88 },
            { year: "2003", type: "north", value: 316 },
            { year: "2003", type: "south", value: -120 },
            { year: "2004", type: "north", value: 318 },
            { year: "2004", type: "south", value: -156 },
            { year: "2005", type: "north", value: 330 },
            { year: "2005", type: "south", value: -123 },
            { year: "2006", type: "north", value: 355 },
            { year: "2006", type: "south", value: -88 },
            { year: "2007", type: "north", value: 366 },
            { year: "2007", type: "south", value: -66 },
            { year: "2008", type: "north", value: 337 },
            { year: "2008", type: "south", value: -45 },
            { year: "2009", type: "north", value: 352 },
            { year: "2009", type: "south", value: -29 },
            { year: "2010", type: "north", value: 377 },
            { year: "2010", type: "south", value: -45 },
            { year: "2011", type: "north", value: 383 },
            { year: "2011", type: "south", value: -88 },
            { year: "2012", type: "north", value: 344 },
            { year: "2012", type: "south", value: -132 },
            { year: "2013", type: "north", value: 366 },
            { year: "2013", type: "south", value: -146 },
            { year: "2014", type: "north", value: 389 },
            { year: "2014", type: "south", value: -169 },
            { year: "2015", type: "north", value: 334 },
            { year: "2015", type: "south", value: -184 }
        ]
    };
}
</script>

```
## 最终效果
![avatar](./imges/BarStack.png)

# 展开数据示例
## 视图
```html
<template>
    <!--
        ref="antvChart"
        class="h_100" 高度100%
        :render="chart.render" 渲染配置
        :fieldConfig="chart.fieldConfig" 字段映射配置
        :transform="chart.transform" 数据处理方法
        :data="chart.data" 数据源
         -->
    <antvChart
        ref="antvChart"
        class="h_100"
        :render="chart.render"
        :fieldConfig="chart.fieldConfig"
        :transform="chart.transform"
        :data="chart.data"
    >
    </antvChart>
</template>
```
```js
<script lang="ts">
import { Component, Vue } from "vue-property-decorator";
import antvChart from "@/components/chart/antv/bar/Stack.vue";
@Component({ name: "antvBarStackFold", components: { antvChart } })
export default class antvBarStackFold extends Vue {
    chart: any = {
        // 渲染配置
        render: {
            // 度量配置
            scale: {
                // 通过fieldConfig把数据映射到了value上
                // 所以这里配置value即可
                value: {
                    // 自动调整 min、max
                    nice: true
                }
            }
        },
        // 字段映射配置
        fieldConfig: {
            label: "year"
        },
        // 数据处理方法
        transform: function (item) {
            // 转换展开后数据将type转换为中文
            item.type = item.type == "north" ? "北方" : "南方";
        },
        // 数据
        data: []
    };
    // 在mounted中对数据做了处理
    data: any = [
        { year: "1996", north: 322, south: 162 },
        { year: "1997", north: 324, south: 90 },
        { year: "1998", north: 329, south: 50 },
        { year: "1999", north: 342, south: 77 },
        { year: "2000", north: 348, south: 35 },
        { year: "2001", north: 334, south: -45 },
        { year: "2002", north: 325, south: -88 },
        { year: "2003", north: 316, south: -120 },
        { year: "2004", north: 318, south: -156 },
        { year: "2005", north: 330, south: -123 },
        { year: "2006", north: 355, south: -88 },
        { year: "2007", north: 366, south: -66 },
        { year: "2008", north: 337, south: -45 },
        { year: "2009", north: 352, south: -29 },
        { year: "2010", north: 377, south: -45 },
        { year: "2011", north: 383, south: -88 },
        { year: "2012", north: 344, south: -132 },
        { year: "2013", north: 366, south: -146 },
        { year: "2014", north: 389, south: -169 },
        { year: "2015", north: 334, south: -184 }
    ];

    mounted() {
        const me = this as any,
            antvChart = me.$refs.antvChart;
        // 根据配置会把data: [{ year: "1996", north: 322, south: 162 }]展开为
        // data: [
        //     { year: "1996", type: "north", value: 322, south: 162 },
        //     { year: "1996", type: "south", value: 162, south: 162 }
        me.chart.data = antvChart.transformFoldData(me.data, [
            "north",
            "south"
        ]);
    }
}
</script>

```
## 最终效果
![avatar](./imges/BarStack.png)



# 翻转xy轴示例
## 视图
```html
<template>
    <!--
        class="h_100" 高度100%
        :render="chart.render" 渲染配置
        :fieldConfig="chart.fieldConfig" 字段映射配置
        :transform="chart.transform" 数据处理方法
        :data="chart.data" 数据源
         -->
    <antvChart
        class="h_100"
        :render="chart.render"
        :fieldConfig="chart.fieldConfig"
        :transform="chart.transform"
        :data="chart.data"
    >
    </antvChart>
</template>
```
```js
<script lang="ts">
import { Component, Vue } from "vue-property-decorator";
import antvChart from "@/components/chart/antv/bar/Stack.vue";
@Component({ name: "antvBarStackTranspose", components: { antvChart } })
export default class antvBarStackTranspose extends Vue {
    chart: any = {
        // 渲染配置
        render: {
            // 坐标系配置
            coordinate: {
                // 翻转xy轴，柱状图、折线图、面积图均可翻转
                actions: [["transpose"]]
            },
            // 度量配置
            scale: {
                // 通过fieldConfig把数据映射到了value上
                // 所以这里配置value即可
                value: {
                    // 自动调整 min、max
                    nice: true
                }
            }
        },
        // 字段映射配置
        fieldConfig: {
            label: "year"
        },
        // 数据处理方法
        transform: function (item) {
            // 转换展开后数据将type转换为中文
            item.type = item.type == "north" ? "北方" : "南方";
        },
        // 数据
        data: [
            { year: "1996", type: "north", value: 322 },
            { year: "1996", type: "south", value: 162 },
            { year: "1997", type: "north", value: 324 },
            { year: "1997", type: "south", value: 90 },
            { year: "1998", type: "north", value: 329 },
            { year: "1998", type: "south", value: 50 },
            { year: "1999", type: "north", value: 342 },
            { year: "1999", type: "south", value: 77 },
            { year: "2000", type: "north", value: 348 },
            { year: "2000", type: "south", value: 35 },
            { year: "2001", type: "north", value: 334 },
            { year: "2001", type: "south", value: -45 },
            { year: "2002", type: "north", value: 325 },
            { year: "2002", type: "south", value: -88 },
            { year: "2003", type: "north", value: 316 },
            { year: "2003", type: "south", value: -120 },
            { year: "2004", type: "north", value: 318 },
            { year: "2004", type: "south", value: -156 },
            { year: "2005", type: "north", value: 330 },
            { year: "2005", type: "south", value: -123 },
            { year: "2006", type: "north", value: 355 },
            { year: "2006", type: "south", value: -88 },
            { year: "2007", type: "north", value: 366 },
            { year: "2007", type: "south", value: -66 },
            { year: "2008", type: "north", value: 337 },
            { year: "2008", type: "south", value: -45 },
            { year: "2009", type: "north", value: 352 },
            { year: "2009", type: "south", value: -29 },
            { year: "2010", type: "north", value: 377 },
            { year: "2010", type: "south", value: -45 },
            { year: "2011", type: "north", value: 383 },
            { year: "2011", type: "south", value: -88 },
            { year: "2012", type: "north", value: 344 },
            { year: "2012", type: "south", value: -132 },
            { year: "2013", type: "north", value: 366 },
            { year: "2013", type: "south", value: -146 },
            { year: "2014", type: "north", value: 389 },
            { year: "2014", type: "south", value: -169 },
            { year: "2015", type: "north", value: 334 },
            { year: "2015", type: "south", value: -184 }
        ]
    };
}
</script>

```
## 最终效果
![avatar](./imges/BarStackTranspose.png)


# 配置与方法
堆叠柱状图继承基础柱状图

## 默认配置
```js
// 默认绘制配置
defaultDraw: Object = {
    // 通过分组类型区分颜色
    color: "type"
};

// 字段映射配置
defaultFieldConfig: Object = {
    // 新增分组类型映射，用于处理多个分类
    type: "type"
};
```