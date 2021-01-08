# 前言
openlayer绘制是基于canvas的，所以掌握一定的canvas基础知识会更容易使用openlayer。

我们在添加几何对象时，样式的处理是很重要的，是核心基础。

openlayer 写法较为复杂在处理样式时需要去创建对应的对象，这里针对常用的fill、stroke、image、text、backgroundFill、backgroundStroke做了配置化处理，无须创建对象直接用配置即可处理样式。

openlayer 写法
``` js
import {Fill, Stroke, Circle, Text, Style} from 'ol/style';
// 填充对象
var fill = new Fill({
    color: 'rgba(255,255,255,0.4)'
});
// 描边对象
var stroke = new Stroke({
    color: '#3399CC',
    width: 1.25
});
var styles = [
    // 样式对象
    // https://openlayers.org/en/latest/apidoc/module-ol_style_Style-Style.html
    new Style({
        // 圆形对象
        image: new Circle({
            // 填充对象
            fill: fill,
            // 描边对象
            stroke: stroke,
            radius: 5
        }),
        // 填充对象
        fill: fill,
        // 描边对象
        stroke: stroke,
        // 文字对象
        text: new Text({
            // 填充对象
            fill: fill,
            text: '标签名称'
        })
    })
];
```

简化后写法
``` js
// 填充配置
var fill = {
    color: 'rgba(255,255,255,0.4)'
};
// 边框配置
var stroke = {
    color: '#3399CC',
    width: 1.25
};
// 样式配置
var style = {
    // 圆形配置
    image: {
        // 填充配置
        fill: fill,
        // 边框配置
        stroke: stroke,
        radius: 5
    },
    // 填充配置
    fill: fill,
    // 边框配置
    stroke: stroke,
    // 文字配置
    text:{
        // 填充对象
        fill: fill,
        text: '标签名称'
    }
};
// 调用方法根据配置生成样式对象
getStyle(style)
```

# 可用方法
``` js
/**
 * 根据配置获取style对象
 *
 * @param {*} style 配置或者方法
 * https://openlayers.org/en/latest/apidoc/module-ol_style_Style-Style.html
 * @return {*} style对象
 * @memberof mixinStyle
 */
getStyle(style: any): any {
}

/**
 * 根据参数生成配置
 * 适用与需要生成各种样式配置的场景
 * 简化了style以下配置，无须创建对象直接配置即可
 * @param {*} [{
 *         fill, 填充配置
 *         https://openlayers.org/en/latest/apidoc/module-ol_style_Fill-Fill.html
 *         image, 图片配置 通过自定义type配置即可创建对应的图形对象，具体说明见getImg方法
 *         https://openlayers.org/en/latest/apidoc/module-ol_style_Image-ImageStyle.html
 *         stroke, 边框配置
 *         https://openlayers.org/en/latest/apidoc/module-ol_style_Stroke-Stroke.html
 *         text, 文字配置
 *         https://openlayers.org/en/latest/apidoc/module-ol_style_Text-Text.html
 *         backgroundFill, 填充背景配置 同fill
 *         backgroundStroke, 边框背景配置 同stroke
 *         ...param 其他配置
 *     }={}]
 * @return {*} 具体配置
 * @memberof mixinStyle
 */
createStyle({
    fill,
    image,
    stroke,
    text,
    backgroundFill,
    backgroundStroke,
    ...param
}: any = {}): any {
}

/**
 * 获取描边对象
 *
 * @param {*} param 具体配置
 * https://openlayers.org/en/latest/apidoc/module-ol_style_Stroke-Stroke.html
 * @return {*} 描边对象
 * @memberof mixinStyle
 */
getStroke(param: any): any {
}

/**
 * 获取填充对象
 *
 * @param {*} param 具体配置
 * https://openlayers.org/en/latest/apidoc/module-ol_style_Fill-Fill.html
 * @return {*} 填充对象
 * @memberof mixinStyle
 */
getFill(param: any): any {
}

/**
 * 获取文字对象
 *
 * @param {*} param 具体配置
 * https://openlayers.org/en/latest/apidoc/module-ol_style_Text-Text.html
 * @return {*} 文字对象
 * @memberof mixinStyle
 */
getText(param: any): any {
}

/**
 * 获取图片对象
 *
 * @param {*} [{
 * type 图片类型
 *   默认获取圆形
 *   regularShape 获取正方形
 *   icon 获取图标,
 *   对应图形对象其他参数
 *   ...param }={}]
 * @return {*} 图片对象
 * @memberof mixinStyle
 */
getImg({ type, ...param }: any = {}): any {
}

/**
 * 获取圆形对象
 *
 * @param {*} param 具体配置
 * https://openlayers.org/en/latest/apidoc/module-ol_style_Circle-CircleStyle.html
 * @return {*} 圆形对象
 * @memberof mixinStyle
 */
getCircle(param: any): any {
}

/**
 * 获取正方形对象
 *
 * @param {*} param 具体配置
 * https://openlayers.org/en/latest/apidoc/module-ol_style_RegularShape-RegularShape.html
 * @return {*} 正方形对象
 * @memberof mixinStyle
 */
getRegularShape(param: any): any {
}

/**
 * 获取图标对象
 *
 * @param {*} param 具体配置
 * https://openlayers.org/en/latest/apidoc/module-ol_style_Icon-Icon.html
 * @return {*} 图标对象
 * @memberof mixinStyle
 */
getIcon(param: any): any {
}
```