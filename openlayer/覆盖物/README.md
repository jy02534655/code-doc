# 示例
## 视图

``` html
<template>
    <!--
    ref="map"
    class="h_100" 高度100%
    :geoCode="map.geoCode" 行政区划编码 geoCode/layers必须配置一个
    -->
    <div class="h_100 map-container c-warning">
        <div class="tip">单击地图任意位置出现覆盖物提示</div>
        <zbMapOpenlayers ref="map" class="h_100" :geoCode="map.geoCode">
        </zbMapOpenlayers>
    </div>
</template>
``` 
``` js
<script lang="ts">
import { Component, Vue } from "vue-property-decorator";
// 引入地图组件
import zbMapOpenlayers from "@/components/map/openlayer/main.vue";
@Component({ name: "OpenlayerOverlay", components: { zbMapOpenlayers } })
export default class OpenlayerOverlay extends Vue {
    map: any = {
        geoCode: "520000"
    };

    created() {
        const me = this as any;
        // 等待视图绘制完毕
        me.$nextTick(() => {
            // 获取地图组件
            const openlayer = me.$refs.map,
                // 获取map对象
                map = openlayer.getMap();
            // 添加一个覆盖物
            openlayer.addElementOverlay(
                {
                    // 覆盖物提示位置
                    positioning: "bottom-center",
                    // 覆盖物偏移值
                    offset: [0, -15]
                },
                {
                    // 自定义数据
                    // 覆盖物标识名称
                    overlayName: "clickOverlay"
                },
                {
                    // 覆盖物html元素样式
                    className: "c-green"
                }
            );
            // 监听map单击事件
            map.on("click", function (evt: any) {
                // 根据覆盖物标识名称获取到覆盖物
                const overlay = openlayer.getOverlayByName("clickOverlay"),
                    // 当前点击位置坐标
                    coordinate = evt.coordinate;
                // 设值覆盖物坐标
                overlay.setPosition(coordinate);
                // 通过覆盖物标识名称设值内容
                // 注意在这里覆盖物标识名称必须是唯一的
                openlayer.setOverlayElementHtml(
                    "clickOverlay",
                    `你点击的位置是<br/>${coordinate[0].toFixed(
                        2
                    )},${coordinate[1].toFixed(2)}`
                );
            });
        });
    }
}
</script>
```
``` sass
<style scoped lang="scss">
.map-container {
    position: relative;
    .tip {
        position: absolute;
        top: 0;
        left: 100px;
    }
}
</style>
```

## 最终效果
![avatar](./imges/overlay.png)

# 可用方法

```js

    /**
     * 创建覆盖物->设置额外数据
     *
     * @param {*} options 覆盖物配置
     * https://openlayers.org/en/latest/apidoc/module-ol_Overlay-Overlay.html
     * @param {*} data 额外数据
     * @return {*} 覆盖物对象
     * @memberof mixinOverlay
     */
    createOverlay(options: any, data: any): any {
    }

    /**
     * 添加覆盖物到地图中
     *
     * @param {*} overlay 覆盖物对象
     * @memberof mixinOverlay
     */
    addOverlay(overlay: any) {
    }

    /**
    * 根据名称获取覆盖物
    *
    * @param {*} overlayName 名称
    * @return {*} 覆盖物对象
    * @memberof mixinLayer
    */
    getOverlayByName(overlayName: any): any {
    }

    /**
    * 根据特征获取覆盖物
    *
    * @param {*} predicate 特征 (Array|Function|Object|string)
    * @return {*} 覆盖物对象
    * @memberof mixinLayer
    */
    getOverlay(predicate: any): any {
    }

    /**
     * 根据名称移除覆盖物
     *
     * @param {string} overlayName 名称
     * @memberof mixinOverlay
     */
    removeOverlayByName(overlayName: string) {
    }

    /**
     * 根据特征移除覆盖物
     *
     * @param {*} predicate 特征 (Array|Function|Object|string)
     * @memberof mixinLayer
     */
    removeOverlay(predicate: any) {
    }

    /**
     * 根据特征获取覆盖物集合
     *
     * @param {*} predicate 特征 (Array|Function|Object|string)
     * @return {*} 覆盖物对象集合
     * @memberof mixinLayer
     */
    getOverlays(predicate: any): any {
    }

    /**
     * 覆盖物html元素移除指定样式
     *
     * @param {string} name 组件名称
     * @param {string} cls 待移除样式
     * @memberof mixinDraw
     */
    removeOverlayElementClass(name: string, cls: string) {
    }

    /**
     * 覆盖物html元素新增指定样式
     *
     * @param {string} name 组件名称
     * @param {string} cls 待添加样式
     * @memberof mixinDraw
     */
    addOverlayElementClass(name: string, cls: string) {
    }

    /**
     * 覆盖物html元素新增/移除指定样式
     *
     * @param {string} name 组件名称
     * @param {string} cls 待处理样式
     * @param {boolean} [isAdd=false] 是否新增
     * @memberof mixinDraw
     */
    changeOverlayElementClass(name: string, cls: string, isAdd: boolean = false): any {
    }

    /**
     * 覆盖物html元素设置样式
     *
     * @param {string} name 组件名称
     * @param {*} className 样式名称
     * @memberof mixinDraw
     */
    setOverlayElementClass(name: string, className: any) {
    }

    /**
     * 覆盖物html元素设置html
     *
     * @param {string} name 组件名称
     * @param {*} innerHTML 指定html
     * @memberof mixinDraw
     */
    setOverlayElementHtml(name: string, innerHTML: any) {
    }

    /**
     * 覆盖物html元素设置属性
     *
     * @param {string} name 组件名称
     * @param {*} data 属性配置
     * @memberof mixinDraw
     */
    setOverlayElement(name: string, data: any) {
    }

    /**
     * 创建覆盖物->设置覆盖物element属性->设置额外数据->将覆盖物添加到地图中
     *
     * @param {*} options 覆盖物配置
     * https://openlayers.org/en/latest/apidoc/module-ol_Overlay-Overlay.html
     * @param {*} data 额外数据
     * @param {*} [elementOptions={}] 覆盖物内置div元素配置
     * @memberof mixinDraw
     */
    addElementOverlay(options: any, data: any, elementOptions: any = {}) {
    }
```

