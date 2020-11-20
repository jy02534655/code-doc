<!-- toc -->
# 按钮
## mixin
``` sass
/*#region 按钮*/
//按钮ui基础mixin
@mixin button( 
    //css名称 - 必须
    $ui,
    //如果$default为空自动添加btn-前缀
    $default: null,
    //高 - 如无必要，请勿设置
    $height:null,
    //行高 - 如无必要，请勿设置 
    $line-height:null,
    //边框圆角 设置时border-width不能为0
    $border-radius:null,
    //边框宽度
    $border-width: 0,
    //边框颜色
    $border-color: null,
    //激活时边框颜色
    $border-color-active: null,
    //鼠标经过时边框颜色
    $border-color-hover: null,
    //禁用时边框颜色
    $border-color-disabled: null,
    //边框样式
    $border-style: null,
    //内边距 - 如无必要，请勿设置 
    $padding: null,
    //背景色
    $background-color: null,
    //激活时背景色 - 如果不设置会给一个默认值
    $background-color-active: null,
    //鼠标经过时背景色 - 如果不设置会给一个默认值
    $background-color-hover: null,
    //禁用时背景色 - 默认为全局$button-default-background-color-disabled 配置
    $background-color-disabled: $button-default-background-color-disabled,
    //文字颜色 - 默认为全局$button-default-color 配置 
    $color: $button-default-color,
    //激活时文字颜色 - 如果不设置会给一个默认值
    $color-active: null,
    //鼠标经过时文字颜色 - 如果不设置会给一个默认值
    $color-hover: null,
    //禁用时文字颜色 - 如果不设置会给一个默认值
    $color-disabled: null,
    //字体大小
    $font-size: null,
) {

    //如果有背景色
    @if $background-color {

        //如果没有设置激活时背景色
        @if $background-color-active==null {
            //自动设置按下时背景色
            $background-color-active: mix(#fff, $background-color, 5%);
        }

        //如果没有设置鼠标经过时背景色
        @if $background-color-hover==null {
            //自动设置鼠标经过时背景色
            $background-color-hover: mix(#000, $background-color, 5%);
        }
    }

    //如果有文字色
    @if $color {

        //如果没有设置激活时文字颜色
        @if $color-active==null {
            //自动设置鼠标按下时文字颜色
            $color-active: mix(#fff, $color, 5%);
        }

        //如果没有设置鼠标经过时文字颜色
        @if $color-hover==null {
            //自动设置鼠标经过时文字颜色
            $color-hover: mix(#000, $color, 5%);
        }

        //如果没有设置禁用时文字颜色
        @if $color-disabled==null {
            //自动设置禁用时文字颜色
            $color-disabled: $color;
        }

        //如果没有设置禁用时边框颜色
        @if $border-color-disabled==null {
            //自动设置禁用时边框颜色
            $border-color-disabled: $color;
        }
    }

    //加.el-button用来保证css权重够高
    .el-button {

        //如果$default为空自动添加btn-前缀
        @if $default==null {
            $ui:btn-#{$ui};
        }

        //根据ui自动生成对应的class
        &.#{$ui} {
            //边框圆角
            @include border-radius($border-radius);
            //背景色
            background-color: $background-color;

            //边框
            border: {
                width: $border-width;
                color: $border-color;
                style: $border-style;
            }

            //高
            height: $height;
            //行高
            line-height: $line-height;
            //内边距
            padding: $padding;
            //字体颜色
            color: $color;
            //字体大小
            font-size: $font-size;

            //设置鼠标按下时样式,避免默认样式污染
            &:focus {
                color: $color;
                border-color: $border-color;
                background-color: $background-color;
            }

            //设置鼠标经过时样式
            &:hover {
                color: $color-hover;
                border-color: $border-color-hover;
                background-color: $background-color-hover;
            }

            //设置激活时样式
            &:active {
                color: $color-active;
                border-color: $border-color-active;
                background-color: $background-color-active;
            }

            //设置禁用时样式
            &.is-disabled {
                color: $color-disabled;
                border-color: $border-color-disabled;
                background-color: $background-color-disabled;
            }
        }
    }
}

/*#endregion*/
```
## 样式
``` sass
/*#region 按钮*/

/*
    重写按钮默认样式
*/
.el-button {
    padding: 10px 12px;
    color: $default-color;
}

//查询 btn-blue
@include button($ui: "blue",
    $background-color: $button-blue-background-color);

//重写默认primary样式同btn-blue
@include button($ui: "el-button--primary", $default:true,
    $background-color: $button-blue-background-color);

//确定 btn-confirm
@include button($ui: "confirm",
    $background-color: $button-confirm-background-color);

//设置按钮 btn-site
@include button($ui: "site",
    $background-color: transparent,
    $background-color-disabled: transparent,
    $color-disabled: $default-placeholder-color,
    $color:$button-site-color);

//清空按钮 btn-clear 
@include button($ui: "clear",
    $background-color: transparent,
    $border-width:1px,
    $color:$button-clear-color, $border-color:$button-clear-border-color);

//无背景按钮 btn-text
@include button($ui: "text",
    $background-color: transparent);

//折叠按钮 btn-contractility
@include button($ui: "contractility",
    $background-color: $button-contractility-background-color,
    $padding:0);

/*#endregion*/
```