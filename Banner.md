> Android轮播控件。支持自定义轮播样式，轮播布局可自定义，目前提供SimpleImageBanner（图片）、SimpleTextBanner（文字）、SimpleGuideBanner（引导页）三种样式的轮播控件。

* 演示效果

![](https://github.com/xuexiangjys/XUI/blob/master/art/wiki/banner.gif)

* 使用案例

```
<com.xuexiang.xui.widget.banner.widget.banner.SimpleImageBanner
        android:id="@+id/sib_the_most_comlex_usage"
        android:layout_width="fill_parent"
        android:layout_height="wrap_content"
        app:bb_barColor="#88000000"
        app:bb_barPaddingBottom="5dp"
        app:bb_barPaddingLeft="10dp"
        app:bb_barPaddingRight="10dp"
        app:bb_barPaddingTop="5dp"
        app:bb_delay="2"
        app:bb_indicatorCornerRadius="3dp"
        app:bb_indicatorGap="8dp"
        app:bb_indicatorGravity="RIGHT"
        app:bb_indicatorHeight="6dp"
        app:bb_indicatorSelectColor="#ffffff"
        app:bb_indicatorStyle="CORNER_RECTANGLE"
        app:bb_indicatorUnselectColor="#88ffffff"
        app:bb_indicatorWidth="6dp"
        app:bb_isAutoScrollEnable="true"
        app:bb_isBarShowWhenLast="true"
        app:bb_isIndicatorShow="true"
        app:bb_isLoopEnable="true"
        app:bb_isTitleShow="true"
        app:bb_period="10"
        app:bb_scale="0.5625"
        app:bb_textColor="#ffffff"
        app:bb_textSize="13.5sp" />
```

* 属性表:(BaseBanner)

属性名 | 类型 | 默认值 | 备注
:-|:-:|:-:|:-
bb_scale| float | 0.5 | Banner高宽比,范围0-1
bb_isLoopEnable | boolean | true | 是否支持循环
bb_delay | integer | 5 | 滚动延时（秒）
bb_period | integer | 5 | 滚动间隔（秒）
bb_isAutoScrollEnable | boolean | true | 是否支持自动滚动
bb_barColor | color | Color.TRANSPARENT | 设置底部背景条颜色
bb_barPaddingLeft | dimension | 10dp | 设置底部背景条padding,单位dp
bb_barPaddingTop | dimension | 居中是6dp，否则是2dp | 设置底部背景条padding,单位dp
bb_barPaddingRight | dimension | 10dp | 设置底部背景条padding,单位dp
bb_barPaddingBottom | dimension | 居中是6dp，否则是2dp | 设置底部背景条padding,单位dp
bb_textColor | color | Color.WHITE | 设置标题文字颜色
bb_textSize | dimension | 14sp | 设置标题文字大小,单位sp
bb_isTitleShow | boolean | true | 设置是否显示标题
bb_isIndicatorShow | boolean | true | 设置是否显示指示器
bb_indicatorGravity | enum | CENTER（LEFT、RIGHT） | 设置指示器位置

* 属性表:(BaseIndicatorBanner)

属性名 | 类型 | 默认值 | 备注
:-|:-:|:-:|:-
bb_indicatorStyle | enum | CORNER_RECTANGLE（DRAWABLE_RESOURCE） | 设置指示器样式
bb_indicatorWidth | dimension | 6dp | 设置指示器宽度,单位dp
bb_indicatorHeight | dimension | 6dp | 设置指示器高度,单位dp
bb_indicatorGap | dimension | 6dp | 设置指示器间距,单位dp
bb_indicatorSelectColor | color | Color.WHITE | 设置指示器选中颜色
bb_indicatorUnselectColor | color | #88ffffff | 设置指示器未选中颜色
bb_indicatorCornerRadius | dimension | 3dp | 设置指示器圆角弧度,单位dp
bb_indicatorSelectRes | reference | / | 设置指示器选中drawable资源
bb_indicatorUnselectRes | reference | / | 设置指示器未选中drawable资源
