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
import antvChart from "@/components/chart/antv/line/Easy.vue";
@Component({ name: "antvLineEasy", components: { antvChart } })
export default class antvLineEasy extends Vue {
    chart: any = {
        // 字段映射配置
        fieldConfig: {
            label: "genre",
            value: "sold"
        },
        // 数据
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
![avatar](./imges/LineEasy.png)

# 配置与方法
简单折线图继承基础柱状图

## 默认配置
```js
// 默认绘制配置
defaultDraw: Object = {
    // 绘制类型为折线图
    type: "line",
    // 单个折线图不需要设置
    color: ""
};

// 默认渲染配置
defaultRender: Object = {
    tooltip: {
        // 是否渲染 tooltipMarkers
        showMarkers: true
    }
};
```
