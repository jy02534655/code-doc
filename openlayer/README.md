# 相关文档

1. 官网网站

    https://openlayers.org/

1. 底图分组扩展

    https://github.com/walkermatt/ol-layerswitcher#api

# 依赖扩展
::安装openlayer

npm install ol
npm i --save-dev @types/ol

::安装 分组扩展

npm install ol-layerswitcher --save

# 相关背景
在气象系统中openlayers使用非常频繁，这里根据一些场景需求按模块封装了一些常见功能，并提供了一些常见方法。

在此文档中提供了一些基础示例，可根据需求组合使用来实现具体需求。

基础模块可用方法如下：
# 可用配置
## mapConfig 地图配置
openlayer-map配置,请勿配置target与view配置,具体可用配置

https://openlayers.org/en/latest/apidoc/module-ol_Map-Map.html
## view 视图配置
openlayer-view配置,具体可用配置

https://openlayers.org/en/latest/apidoc/module-ol_View-View.html

```js
// 默认配置
defaultsView: Object = {
    // 默认坐标系配置
    // 有EPSG:4326和EPSG:3857
    // 如无必要请勿修改
    projection: "EPSG:4326",
    minZoom: 0,
    zoom: 12,
    maxZoom: 28
};
```
## center 默认中心点
地图默认中心点，使用layers配置显示底图时必须设值。也可以在view中配置
# 可用方法

``` js
/**
 * 获取地图对象
 * @returns {any}
 */
getMap() {
}

/**
 * 获取基础图层对象，用于管理地图的中心、分辨率和旋转等。
 * @returns {any}
 */
getView() {
}
```