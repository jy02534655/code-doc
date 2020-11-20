<!-- toc -->
# 背景图片
## mixin
``` sass
/*#region 背景图片*/

/*
    设置背景图片大小
*/
@mixin bg-size($size...) {
    -moz-background-size: $size;
    -o-background-size: $size;
    -webkit-background-size: $size;
    background-size: $size;
}

/*
    设置背景图片大小与定位
    默认不平铺 background-repeat: no-repeat;

    $size background-size
    $position background-position 默认为center
*/
@mixin bg($size, $position: center) {
    @include bg-size($size);
    background-repeat: no-repeat;
    background-position: $position;
}

/*
    用于批量生成背景图片css
    $path 图片文件夹路径
    $prefix css前缀
    $list... 待生成css列表

    @include bg-list(
        "~@/assets/imges/ico/shop/",
        "ico",
        "car",
        "card"
    );

    会生成 
    .ico-car { background-image: url("~@/assets/imges/ico/shop/car.png") }
    .ico-card { background-image: url("~@/assets/imges/ico/shop/card.png") }
    注意图片名称必须是car.png card.png 与 $list...中的名称对应
*/
@mixin bg-list($path, $prefix, $list...) {

    //遍历生成背景图片样式
    @each $animal in $list {
        .#{$prefix}-#{$animal} {
            background-image: url("#{$path}#{$animal}.png");
        }
    }
}

/*
    用于批量生成ico图标css
    调用了bg-list方法 $prefix 默认为ico

    $path 图片文件夹路径
    $list... 待生成css列表
    @include ico-list(
        "~@/assets/imges/ico/shop/",
        "car",
        "card"
    );

    会生成 
    .ico-car { background-image: url("~@/assets/imges/ico/shop/car.png") }
    .ico-card { background-image: url("~@/assets/imges/ico/shop/card.png") }
    注意图片名称必须是car.png card.png 与 $list...中的名称对应
*/
@mixin ico-list($path, $list...) {
    @include bg-list($path, 'ico', $list...);
}

/*
    用于批量生成ico图标css
    调用了bg-list方法 $prefix 默认为img

    $path 图片文件夹路径
    $list... 待生成css列表
    @include img-list(
        "~@/assets/imges/ico/shop/",
        "car",
        "card"
    );

    会生成 
    .img-car { background-image: url("~@/assets/imges/ico/shop/car.png") }
    .img-card { background-image: url("~@/assets/imges/ico/shop/card.png") }
    注意图片名称必须是car.png card.png 与 $list...中的名称对应
*/
@mixin img-list($path, $list...) {
    @include bg-list($path, 'img', $list...);
}

/*#endregion*/

```
## 样式
``` sass
/*#region 背景图片*/

/*
    背景图片自适应，不平铺，居中
    background-size:contain
    background-repeat: no-repeat
    background-position: center
*/
.bg-contain {
    @include bg(contain);
}

/*
    背景图片自动，不平铺，居中
    background-size:auto
    background-repeat: no-repeat
    background-position: center
*/
.bg-auto {
    @include bg(auto);
}

/*
    背景图片剪切，不平铺，居中
    background-size:cover
    background-repeat: no-repeat
    background-position: center
*/
.bg-cover {
    @include bg(cover);
}

/*
    背景图片铺满，不平铺，居中
    background-size:100% 100%
    background-repeat: no-repeat
    background-position: center
*/
.bg-100 {
    @include bg(100% 100%);
}

/*
    背景图片自适应，不平铺，靠左居中
    background-size:contain
    background-repeat: no-repeat
    background-position: left center
*/
.bg-left {
    @include bg(contain, left center);
}
/*#endregion*/
```
```