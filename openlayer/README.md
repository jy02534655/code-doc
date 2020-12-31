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