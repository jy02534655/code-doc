# 示例
# 视图

``` html
<template>
    <!--
    ref="map"
    class="h_100" 高度100%
    :center="map.center" 地图默认中心点
    :mapConfig="map.mapConfig" openlayer-map配置
    :view="map.view" openlayer-view配置
    :layers="map.layers" 自定义底图配置
    :layersFieldConfig="map.layersFieldConfig" 底图数据字段映射配置
    -->
    <zbMapOpenlayers
        ref="map"
        class="h_100"
        :center="map.center"
        :mapConfig="map.mapConfig"
        :view="map.view"
        :layers="map.layers"
        :layersFieldConfig="map.layersFieldConfig"
    >
    </zbMapOpenlayers>
</template>
<script lang="ts">
import { Component, Vue } from "vue-property-decorator";
// 引入地图组件
import zbMapOpenlayers from "@/components/map/openlayer/main.vue";
``` 

``` js
@Component({ name: "OpenlayerBase", components: { zbMapOpenlayers } })
export default class OpenlayerBase extends Vue {
    map: any = {
        // 地图默认中心点，使用layers配置显示底图时必须设值
        // 也可以在view中配置
        center: [107, 26.8],
        // openlayer-map配置,具体可用配置
        // https://openlayers.org/en/latest/apidoc/module-ol_Map-Map.html
        // 请勿配置target与view配置
        mapConfig: null,
        // openlayer-view配置,具体可用配置
        // https://openlayers.org/en/latest/apidoc/module-ol_View-View.html
        // 默认配置为
        // {
        //     // 默认坐标系配置
        //     // 有EPSG:4326和EPSG:3857
        //     // 如无必要请勿修改
        //     projection: "EPSG:4326",
        //     minZoom: 0,
        //     zoom: 12,
        //     maxZoom: 28
        // },
        view: {
            zoom: 8
        },
        // 底图配置组
        layers: [
            {
                // 请求路径
                url: "http://11.1.1.49:9013/geoserver/gzwlw/wms",
                // 请求参数
                params: {
                    layers: "gzwlw:city_region"
                },
                // 分组类型 base:底图 map:数据图
                // 设值为base的底图同时只能存在一个
                type: "base",
                // 标题 用于分组显示
                title: "市级",
                // 底图类型 Tile:瓦片 Image:图片
                layertype: "Tile"
            },
            {
                url: "http://11.1.1.49:9013/geoserver/gzwlw/wms",
                params: {
                    layers: "gzwlw:county_region"
                },
                type: "base",
                title: "县级",
                layertype: "Tile"
            }
        ],
        // 底图数据字段映射配置
        // 以下为默认配置
        layersFieldConfig: {
            url: "url",
            params: "params",
            type: "type",
            title: "title",
            layertype: "layertype"
        }
    };
}
</script>
```

## 最终效果
![avatar](./imges/base.png)

# 可用方法

```js
    /**
    * 设置中心点
    *
    * @param {any}  v 中心点,同center配置
    */
    setCenter(v: any) {
    }
    /**
     * 根据底图配置组添加底图
     * @param {any} v: any 配置组数据，同layers配置
     */
    addLayers(v: any) {
    }

    /**
     * 移除所有底图（通过layers配置和addLayers方法添加的底图）
     * 注意底图插件本身不会被删除
     *
     * @memberof mixinLayer
     */
    removeAllBaselayer() {
    }

    /**
     * 创建图层->添加图层->添加特性对象
     *
     * @param {*} {
     * name 图层名称,
     * layerType 图层类型 默认为普通图层
     * style 图层样式,具体用法见Style模块
     * source 数据源配置
     *  ...params 图层配置
     * } params
     * @param {*} features 特性对象集合
     * @memberof mixinLayer
     */
    loadLayer(params: any, features: any) {
    }

    /**
     * 创建图层->添加图层
     *
     * @param {*} {
     * name 图层名称
     * layerType 图层类型 默认为普通图层
     * style 图层样式,具体用法见Style模块
     * source 数据源配置
     *  ...params 图层配置
     * } params
     * @param {boolean} [isMultiple=false] 是否支持重名
     * 假如需要添加多张静态底图时允许重名
     * @return {*}  底图对象
     * @memberof mixinLayer
     */
    addLayer(params: any = {}, isMultiple: boolean = false): any {
    }

    /**
     * 创建图层
     *
     * @param {*} {
     * name 图层名称
     * 
     * 
     * layerType 图层类型 默认为普通图层
     * 
     * Tile:
     * 图层对应 ol/layer/Tile
     * https://openlayers.org/en/latest/apidoc/module-ol_layer_Tile-TileLayer.html 
     * 数据源对应 ol/source/Tile
     * https://openlayers.org/en/latest/apidoc/module-ol_source_Tile-TileSource.html
     * 
     * Image
     * 图层对应 ol/layer/Image
     * https://openlayers.org/en/latest/apidoc/module-ol_layer_Image-ImageLayer.html
     * 数据源对应 ol/source/Image
     * https://openlayers.org/en/latest/apidoc/module-ol_source_Image-ImageSource.html
     * 
     * ImageStatic
     * 图层对应 ol/layer/Image
     * https://openlayers.org/en/latest/apidoc/module-ol_layer_Image-ImageLayer.html
     * 数据源对应 ol/source/ImageStatic
     * https://openlayers.org/en/latest/apidoc/module-ol_source_ImageStatic-Static.html
     * 
     * 普通图层
     * 图层对应 ol/layer/Vector
     * https://openlayers.org/en/latest/apidoc/module-ol_layer_Vector-VectorLayer.html
     * 数据源对应 ol/source/Vector
     * https://openlayers.org/en/latest/apidoc/module-ol_source_Vector-VectorSource.html
     * 
     * 
     * style 图层样式,具体用法见Style模块
     * source 数据源配置
     *  ...params 图层配置
     * } params
     * @param {boolean} [isMultiple=false] 是否支持重名
     * @return {*}  底图与底图数据对象 { layer, source }
     * @memberof mixinLayer
     */
    createLayer(
        { name, layerType, style, source, ...params }: any
    ): any {
    }

    /**
     * 根据名称获取指定图层
     *
     * @param {string} name 图层名称
     * @return {*} 图层对象
     * @memberof mixinLayer
     */
    getLayer(name: string): any {
    }

    /**
     * 根据名称移除图层
     *
     * @param {string} name 图层名称
     * @memberof mixinLayer
     */
    removeLayerByName(name: string) {
    }

    /**
     * 根据特征移除图层
     *
     * @param {*} predicate 特征 (Array|Function|Object|string)
     * @memberof mixinLayer
     */
    removeLayer(predicate: any) {
    }

    /**
     * 根据特征获取图层集合
     *
     * @param {*} predicate 特征 (Array|Function|Object|string)
     * @return {*} 图层集合
     * @memberof mixinFeature
     */
    getLayers(predicate: any): any {
    }

    /**
     * 获取所有图层
     *
     * @return {*} 图层集合
     * @memberof mixinLayer
     */
    getAllLayers(): any {
    }

    /**
     *获取图层数据源
     *
     * @param {string} name 图层名称
     * @return {*} 图层数据源对象
     * @memberof mixinFeature
     */
    getLayerSource(name: string): any {
    }
```

