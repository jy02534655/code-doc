# 示例
## 视图

``` html
<template>
    <!--
    ref="map"
    class="h_100" 高度100%
    :geoCode="map.geoCode" 行政区划编码 geoCode/layers必须配置一个
    :drawList="map.drawList" 画布可用模块
    @drawend="onDrawend" 绘制结束后抛出事件
    -->
    <zbMapOpenlayers
        ref="map"
        class="h_100"
        :geoCode="map.geoCode"
        :drawList="map.drawList"
        @drawend="onDrawend"
    >
    </zbMapOpenlayers>
</template>
``` 
``` js
<script lang="ts">
import { Component, Vue } from "vue-property-decorator";
// 引入地图组件
import zbMapOpenlayers from "@/components/map/openlayer/main.vue";

@Component({ name: "OpenlayerDraw", components: { zbMapOpenlayers } })
export default class OpenlayerDraw extends Vue {
    map: any = {
        geoCode: "520000",
        // 画布可用模块,对应drawControls配置第一级名称
        drawList: ["line", "polygon", "circle", "clear"]
    };
    // 绘制结束后
    // type 绘制类型
    // list 绘制点位集合
    onDrawend(type: string, list: any) {
        console.log("onDrawend", type, list);
    }
}
</script>
```

## 最终效果
![avatar](./imges/draw.png)

# 配置与方法
## 可用配置
### drawList 画布可用模块
对应drawControls配置第一级名称，不包括<font color="red">helpMsg</font>
### drawControls 绘制组件组配置
```js
// 默认配置
defaultDrawControls: any = {
    // 绘制开始提示语
    helpMsg: '单击此处开始绘图',
    // 绘制线配置
    line: {
        // 绘制类型
        // 可用绘制类型如下
        // 请勿随意更改
        // https://openlayers.org/en/latest/apidoc/module-ol_geom_GeometryType.html
        type: 'LineString',
        // 绘制提示语
        helpMsg: '单击此处可继续绘制线条',
        // 控件按钮
        btn: {
            // 提示文案
            title: '绘制线',
            // 按钮样式
            className: "ico ico-line"
        }
    },
    // 绘制多边形配置
    polygon: {
        type: 'Polygon',
        helpMsg: '单击此处可继续绘制多边形',
        btn: {
            title: '绘制多边形',
            className: "ico ico-polygon"
        }
    },
    // 绘制圆配置
    circle: {
        type: 'Circle',
        helpMsg: '单击此处可继续绘制圆',
        btn: {
            title: '绘制圆',
            className: "ico ico-circle"
        }
    },
    // 清除功能
    clear: {
        btn: {
            title: '清除',
            className: "ico ico-clear"
        }
    }
}
```

### drawLayer 画布图层配置
用于绘制结束后显示
```js
// 对应createLayer方法中的普通图层配置参数
// 默认配置
defaultsDrawLayer: Object = {
    style: {
        fill: {
            color: "rgba(255, 255, 255, 0.5)"
        },
        stroke: {
            color: "blue",
            width: 1
        }
    }
};
```
### drawConfig 画布配置
不可配置<font color="red">source</font>、<font color="red">type</font>

https://openlayers.org/en/latest/apidoc/module-ol_layer_Layer-Layer.html
```js
// 默认配置
defaultsDrawdrawConfig: Object = {
    style: {
        fill: {
            color: "rgba(255, 255, 255, 0.2)"
        },
        stroke: {
            color: "rgba(0, 0, 0, 0.5)",
            lineDash: [10, 10],
            width: 2
        },
        image: {
            radius: 5,
            stroke: {
                color: "rgba(0, 0, 0, 0.7)"
            },
            fill: {
                color: "rgba(255, 255, 255, 0.2)"
            }
        }
    }
};
```
## 可用方法

```js
/**
 * 结束绘制并清除画布
 *
 * @memberof mixinDraw
 */
clearDraw() {
}

/**
 * 结束绘制
 *
 * @memberof mixinDraw
 */
endDraw() {
}

```

