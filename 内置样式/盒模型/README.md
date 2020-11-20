<!-- toc -->
# 盒模型
## mixin
``` sass
/*#region 盒模型*/
/*
    生成盒模型基础布局方法
    
    $direction flex-direction 主轴方向
    左到右（默认） | 右到左 | 上到下 | 下到上
    row | row-reverse | column | column-reverse;
*/
@mixin box-display($direction) {
    flex-direction: $direction;
    /* 老版本语法: Safari, iOS, Android browser, older WebKit browsers. */
    display: -webkit-box;
    /* 老版本语法: Firefox (buggy) */
    display: -moz-box;
    /* 混合版本语法: IE 10 */
    display: -ms-flexbox;
    /* 新版本语法: Chrome 21+ */
    display: -webkit-flex;
    display: flex;
}

/*
    生成盒模型尺寸方法
    $value flex-grow、box-flex、flex
    盒模型尺寸一般为数字
*/
@mixin box-flex($value) {
    flex-grow: $value;
    -moz-box-flex: $value;
    -webkit-box-flex: $value;
    box-flex: $value;
    flex: $value;
}

/*
    生成盒主轴对齐与交叉轴对齐方式

    $align align-items 交叉轴对齐方式
    顶部对齐（默认） | 底部对齐 | 居中对齐 | 上下对齐并铺满 | 文本基线对齐
    flex-start | flex-end | center | baseline | stretch;

    $justify justify-content 主轴对齐方式
    左对齐（默认） | 右对齐 | 居中对齐 | 两端对齐 | 平均分布
    flex-start | flex-end | center | space-between | space-around;
*/
@mixin box-align($align, $justify) {
    justify-content: $justify;
    align-items: $align;
}

/*#endregion*/
```
## 样式
``` sass
/*#region 盒模型*/
/*主轴方向：左到右（默认） | 右到左 | 上到下 | 下到上*/
// flex-direction: row | row-reverse | column | column-reverse;

/*换行：不换行（默认） | 换行 | 换行并第一行在下方*/
// flex-wrap: nowrap | wrap | wrap-reverse;

/*主轴方向和换行简写*/
// flex-flow: <flex-direction> || <flex-wrap>;

/*主轴对齐方式：左对齐（默认） | 右对齐 | 居中对齐 | 两端对齐 | 平均分布*/
// justify-content: flex-start | flex-end | center | space-between | space-around;

/*交叉轴对齐方式：顶部对齐（默认） | 底部对齐 | 居中对齐 | 上下对齐并铺满 | 文本基线对齐*/
// align-items: flex-start | flex-end | center | baseline | stretch;

/*多主轴对齐：顶部对齐（默认） | 底部对齐 | 居中对齐 | 上下对齐并铺满 | 上下平均分布*/
// align-content: flex-start | flex-end | center | space-between | space-around | stretch;

/*
    横向布局
    flex-direction: row
*/
.bh {
    @include box-display(row);
}

/*
    竖向布局
    flex-direction: column
*/
.bv {
    @include box-display(column);
}

/*
    b1到b17
    循环遍历生成 flex 1到 17
*/
@for $i from 1 through 17 {
    .b#{$i} {
        @include box-flex($i);
    }
}

/*
    交叉轴、主轴居中对齐
    align-items: center
    justify-content: center
*/
.bc {
    @include box-align(center, center);
}

/*
    交叉轴居中对齐、主轴右对齐
    align-items: center
    justify-content: flex-end
*/
.bend {
    @include box-align(center, flex-end);
}

/*
    交叉轴居中对齐、主轴左对齐
    align-items: center
    justify-content: flex-start
*/
.bstart {
    @include box-align(center, flex-start);
}

/*
    交叉轴居中对齐、主轴两端对齐
    align-items: center
    justify-content: space-between
*/
.bbetween {
    @include box-align(center, space-between);
}

/*
    交叉轴居中对齐、主轴平均分布
    align-items: center
    justify-content: space-around
*/
.baround {
    @include box-align(center, space-around);
}

/*
    盒模型自动换行
*/
.bwrap {
    display: flex;
    flex-wrap: wrap;
}

/*#endregion*/
```