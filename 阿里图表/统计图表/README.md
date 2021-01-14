# 相关文档

官网网站

https://g2.antv.vision/zh

# 依赖扩展
npm install @antv/g2 --save

:: 处理数据

npm install @antv/data-set

# 相关背景
统计图表展示属于常见需求，最近阿里图表异军突起，在未来将是流行趋势，这里对阿里图表进行了简单封装，将繁琐的代码转换为配置。
核心代码大部分都在Base组件中，扩展子组件设值默认配置来实现不同的展示需求。少部分情况下子组件会有一部分配置逻辑代码。

# 可用配置

## config 图表基础配置

仔细观察官方示例，创建图表代码大体如下。

可用配置参考https://g2.antv.vision/zh/docs/api/general/chart
``` js
const chart = new Chart({
  container: 'container',
  autoFit: true,
  height: 500,
});
```
在组件中可以通过<font color="red">config</font>来进行配置，并内置如下默认配置，注意请不要配置<font color="red">container</font>配置。
```js
defaultConfig: Object = {
    // 图表是否自适应容器宽高
    autoFit: true,
    // 图表的内边距
    padding: [20, 20, 95, 80]
};
```

## render 图表渲染配置
仔细观察官方示例，创建图表后可以通过图表对象直接设置坐标系、度量、提示、图例、坐标轴、交互模式等
```js
chart.coordinate('theta', {
  radius: 0.75
});
chart.tooltip({
  showMarkers: false
});
```
在组件中可以通过<font color="red">render</font>来进行配置，Base组件并无默认配置，它的子组件会根据展示需求设置默认配置。

1. coordinate 坐标系配置

    https://g2.antv.vision/zh/docs/api/general/coordinate/#gatsby-focus-wrapper
1. scale 度量配置

    https://g2.antv.vision/zh/docs/api/general/scale
1. tooltip 提示配置

    https://g2.antv.vision/zh/docs/api/general/tooltip
1. legend 图例配置

    https://g2.antv.vision/zh/docs/api/general/legend
1. axis 坐标轴配置

    https://g2.antv.vision/zh/docs/api/general/axis
1. interaction 交互模式配置

    https://g2.antv.vision/zh/docs/api/general/interaction

## draw 图表绘制配置
在此之后根据展示需求去创建不同绘制对象然后设值绘制样式
``` js
const interval = chart
    .interval()
    .adjust("stack")
    .position("value")
    .color("type", ["#063d8a", "#1770d6", "#47abfc", "#38c060"])
    .style({ opacity: 0.4 })
    .state({
        active: {
            style: (element) => {
                const shape = element.shape;
                return {
                    matrix: Util.zoom(shape, 1.1)
                };
            }
        }
    })
    .label("type", (val) => {
        const opacity = val === "四线及以下" ? 1 : 0.5;
        return {
            offset: -30,
            style: {
                opacity,
                fill: "white",
                fontSize: 12,
                shadowBlur: 2,
                shadowColor: "rgba(0, 0, 0, .45)"
            },
            content: (obj) => {
                return obj.type + "\n" + obj.value + "%";
            }
        };
    });
```
在组件中可以通过<font color="red">draw</font>来进行配置，并内置如下默认配置
```js
defaultDraw: Object = {
    // 图表类型 string或者string数组
    type: "interval",
    // 数据调整方式
    adjust: "stack"
};
```
1. type 图表类型
    string或者string数组

    https://g2.antv.vision/zh/docs/api/general/geometry/#chartpointoptions
    1. <font color="red">interval</font> 柱状图、直方图、南丁格尔玫瑰图、饼图、条形环图（玉缺图）、漏斗图
    1. <font color="red">point</font> 点图、折线图中的点等
    1. <font color="red">line</font> 折线图、曲线图、阶梯线图等
    1. <font color="red">area</font> 区域图（面积图）、层叠区域图、区间区域图等
    1. <font color="red">path</font> 路径图，地图上的路径等
    1. <font color="red">polygon</font> 色块图（像素图）、热力图、地图等
    1. <font color="red">edge</font> 流程图、树、弧长连接图、和弦图、桑基图等
    1. <font color="red">heatmap</font> 热力图
    1. <font color="red">schema</font>  k 线图，箱型图
1. typeParams 图形配置
1. color 颜色映射配置
    ```js
    // 动态设值
    color: [
        "value",
        function (value) {
            if (value > 50) {
                return "red";
            }
            return "green";
        }
    ]
    ```
    ```js
    // 指定字段自动映射颜色
    color: 'label'
    ```
1. position 坐标系配置

    https://g2.antv.vision/zh/docs/manual/concepts/geometry/overview
    
    在组件中做了数据映射，所以一般情况下只有以下两种配置,通常情况下你不需要进行设置，组件会自动处理
    ```js
    // xy坐标系如下配置，如柱状图、折线图、南丁格尔玫瑰图
    position:'label*value'
    ```
    ```js
    //只有一个坐标系的如下配置，如饼状图
    position:'value'
    ```
1. adjust 数据调整方式

    https://g2.antv.vision/zh/docs/api/general/adjust/#gatsby-focus-wrapper

## on 事件监听
https://g2.antv.vision/zh/docs/api/general/event

在组件中可以通过<font color="red">on</font>来监听相关事件，并内置如下监听，如非必须请勿覆盖。
```js
defaultOn: Object = {
    // 监听点击事件
    "element:click": (ev) => {
        // 获取具体数据
        const me = this as any,
            shape = ev.gEvent.shape,
            element = shape.get("element"),
            data = element.getModel().data;
        // 抛出事件elementclick
        me.elementclick(data, ev);
    }
};
```
``` js
// 直接监听
on:{
// eventName 事件名称
// 监听触发事件
eventName:function(){}
}
```
``` js
// 配置监听
on:{
    // eventName 事件名称
    eventName:{
        // 是否只监听一次
        isOnce:true,
        // 监听触发事件
        handler:function(){}
    }
}
```

## transform 数据处理方法
用于将单条数据处理为你想要的格式
```js
// 数据处理方法
transform: function (item) {
    // 转换展开后数据将type转换为中文
    item.type = item.type == "north" ? "北方" : "南方";
}
```

## data 数据源
图表数据源

## fieldConfig 字段映射配置
通过此配置将数据源中的数据转为固定的格式,默认配置如下
```js
defaultFieldConfig: Object = {
    label: "label",
    value: "value"
};
```
data数据将被转换为  
```js
data:any=[{
    label: 'label',
    value: 1
    // 其他字段
    // ...params
}]
```
# 默认事件
## elementclick
```js
// data 点中数据
// ev 事件对象
elementclick(data, ev){
     console.log(data, ev);
}
```

# 可用方法

```js
// 获取图表对象
getChart() {
}

/**
 * 绘制图表
 * @param {any} chart 图表对象/绘制对象
 * @param {any} type 图表类型 string或者string数组
 * @param {any} {
 * typeParams 图形配置,
 * https://g2.antv.vision/zh/docs/api/general/geometry/#chartpointoptions
 * ...params 配置
 * }
 */
drawChart(chart: any, type: any, { typeParams = {}, ...params } = {}) {
}

/**
 * 初始化图表 渲染/绘制 配置
 * @param {any} chart 图表对象/绘制对象
 * @param {any} params 配置
 */
initChartByParams(chart: any, params: any = {}) {
}

/** 展开数据
 * https://g2.antv.vision/zh/docs/manual/dataset/overview
 * 初始化图表 渲染/绘制 配置
 * @param {any} data 数据源
 * @param {any} fields 需要展开的字段
 * @return {*} 展开后数据
 */
transformFoldData(data: any, fields: any) {
}

```
