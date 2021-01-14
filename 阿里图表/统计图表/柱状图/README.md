# 示例
## 视图
```html
<template>
    <!--
        class="h_100" 高度100%
        :fieldConfig="chart.fieldConfig" 字段映射配置
        :data="chart.data" 数据源
         -->
    <antvChart
        class="h_100"
        :fieldConfig="chart.fieldConfig"
        :data="chart.data"
    >
    </antvChart>
</template>
```
```js
<script lang="ts">
import { Component, Vue } from "vue-property-decorator";
import antvChart from "@/components/chart/antv/bar/Base.vue";
@Component({ name: "antvBarBase", components: { antvChart } })
export default class antvBarBase extends Vue {
    chart: any = {
        // 字段映射配置
        fieldConfig: {
            label: "genre",
            value: "sold"
        },
        // 数据源
        data: [
            { genre: "Sports", sold: 275 },
            { genre: "Strategy", sold: 115 },
            { genre: "Action", sold: 120 },
            { genre: "Shooter", sold: 350 },
            { genre: "Other", sold: 150 }
        ]
    };
}
</script>
```
## 最终效果
![avatar](./imges/BarBase.png)

# 配置与方法
柱状图继承基础图表

## 默认配置
```js
// 默认渲染配置
defaultRender: Object = {
    // 提示
    tooltip: {
        // 是否合并当前点对应的所有数据并展示
        shared: true,
        // 是否渲染 tooltipMarkers
        showMarkers: false
    },
    //  交互模式
    // 鼠标移动到图例选项时，图例项高亮，对应的图形高亮
    interaction: "active-region"
};
```

## 扩展默认配置
```js
// 柱状图、折线图等图表坐标轴一般为xy坐标系
// 推荐直接使用xAxis和yAxis配置对应坐标轴
// https://g2.antv.vision/zh/docs/api/general/axis
defaultAxis: Object = {
    // 坐标轴线
    line: {
        // 样式
        style: {
            // 描边颜色
            stroke: "#D9D9D9"
        }
    }
};
```
## 可用扩展配置
1. xAxis x轴配置
1. yAxis y轴配置 
