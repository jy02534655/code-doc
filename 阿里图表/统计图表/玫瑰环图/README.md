# 示例
## 视图
```html
<template>
    <!--
        class="h_100" 高度100%
        :draw="chart.draw" 绘制配置
        :fieldConfig="chart.fieldConfig" 字段映射配置
        :data="chart.data" 数据源
         -->
    <antvChart
        class="h_100"
        :draw="chart.draw"
        :fieldConfig="chart.fieldConfig"
        :data="chart.data"
    >
    </antvChart>
</template>
```
```js
<script lang="ts">
import { Component, Vue } from "vue-property-decorator";
import antvChart from "@/components/chart/antv/pie/Rose.vue";
@Component({ name: "antvPieRose", components: { antvChart } })
export default class antvPieRose extends Vue {
    chart: any = {
        draw: {
            // 数据标签
            label: [
                // 通过fieldConfig把数据映射到了value上
                // 所以这里配置value即可
                "value",
                {
                    // 样式
                    style: {
                        // 填充色
                        fill: "red"
                    },
                    // 内容
                    content: (data: any) => {
                        return `${data.label}: ${data.percent * 100}%`;
                    }
                }
            ]
        },
        // 字段映射配置
        fieldConfig: {
            label: "item",
            value: "count"
        },
        data: [
            { item: "事例一", count: 40, percent: 0.4 },
            { item: "事例二", count: 21, percent: 0.21 },
            { item: "事例三", count: 17, percent: 0.17 },
            { item: "事例四", count: 13, percent: 0.13 },
            { item: "事例五", count: 9, percent: 0.09 }
        ]
    };
}
</script>
```
## 最终效果
![avatar](./imges/PieRose.png)

# 配置与方法
南丁格尔玫瑰环图继承基础饼图

## 默认配置
```js
// 坐标系默认配置
// 可覆盖
defaultRender: Object = {
    coordinate: {
        // 南丁格尔玫瑰环图使用这种坐标系
        type: "polar",
        cfg: {
            // 内圆大小
            innerRadius: 0.6
        }
    },
    // 不显示坐标轴
    axis: false
};
```
