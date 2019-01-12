> 进度条是Android比较重要的控件，常用于数据加载中。进度条按表现形式可分为水平进度条和环形进度条，按功能又可分为有进度和无进度的进度条。

### MaterialProgressBar

* 演示效果

![](https://github.com/xuexiangjys/XUI/blob/master/art/wiki/materialprogressbar.png)

* 使用案例

```
<com.xuexiang.xui.widget.progress.materialprogressbar.MaterialProgressBar
    style="@style/Widget.MaterialProgressBar.ProgressBar.Horizontal"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:progress="30"
    android:secondaryProgress="60"
    app:mpb_progressStyle="horizontal" />
        
        
<com.xuexiang.xui.widget.progress.materialprogressbar.MaterialProgressBar
    style="@style/Widget.MaterialProgressBar.ProgressBar.Small"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:layout_gravity="right|bottom"
    android:indeterminate="true" />
        
<com.xuexiang.xui.widget.progress.materialprogressbar.MaterialProgressBar
    android:id="@+id/normal_background_progress"
    style="@style/Widget.MaterialProgressBar.ProgressBar"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:layout_gravity="end|bottom"
    android:indeterminate="false"
    app:mpb_showProgressBackground="true" />
```

* 属性表: (MaterialProgressBar)

属性名 | 类型 | 默认值 | 备注
:-|:-:|:-:|:-
mpb_progressStyle | enum | circular（horizontal） | 进度条的样式：环形或水平
mpb_setBothDrawables | boolean | false | 无论进度 determinate（确定）或 indeterminate（不确定）的drawables都可以设置在进度条上
mpb_useIntrinsicPadding | boolean | true | 是否使用进度条内部的padding
mpb_showProgressBackground | boolean | Horizontal（true）
Circular（false） | 进度条是否必须有背景
mpb_determinateCircularProgressStyle | enum | Normal（dynamic） | 进度确定的环形进度条样式：normal和dynamic
mpb_progressTint | color|reference | / | 进度条的主色调
mpb_progressTintMode | enum | / | 进度条色调的叠加模式
mpb_secondaryProgressTint | color|reference | / | 进度条的次色调
mpb_secondaryProgressTintMode | enum | / | 进度条次色调的叠加模式
mpb_progressBackgroundTint | color|reference | / | 进度条背景的色调
mpb_progressBackgroundTintMode | enum | / | 进度条背景色调的叠加模式
mpb_indeterminateTint | color|reference | / | 不确定进度的进度条色调
mpb_indeterminateTintMode | enum | / | 不确定进度的进度条色调的叠加模式

### LoadingView

> 环形Loading加载控件，可自定义loading的样式效果。有圆弧旋转loading控件（ARCLoadingView），旋转加载动画控件（RotateLoadingView），自定义加载布局（LoadingViewLayout）。

* 使用案例

```
<com.xuexiang.xui.widget.progress.loading.ARCLoadingView
    android:id="@+id/arc_loading"
    android:layout_width="120dp"
    android:layout_height="120dp"
    android:layout_margin="20dp"
    app:lv_auto="false"
    app:lv_has_icon="false" />
```

* 属性表: (LoadingView)【ARCLoadingView、RotateLoadingView】

属性名 | 类型 | 默认值 | 备注
:-|:-:|:-:|:-
lv_width | dimension | 6dp | loading加载画笔的粗细
lv_color | color | #299EE3 | loading加载画笔的颜色
lv_speed | integer | 5 | loading加载旋转的速度
lv_has_icon | boolean | true | 是否有loading中心的图标
lv_icon | reference | 应用图标 | loading中心的图标
lv_icon_scale | float | 0.5 | loading中心图标缩放的比例
lv_arc_degree | integer | 315 | 圆弧的角度
lv_auto | boolean | true | 是否自动旋转，无需人工控制
lv_arc_single | boolean | false | 是否单弧旋转

* 属性表: (LoadingViewLayout)

属性名 | 类型 | 默认值 | 备注
:-|:-:|:-:|:-
lvl_icon | reference | 应用图标 | loading中心的图标
lvl_message | string | “数据加载中...” | loading提示信息

### MiniLoadingView

> 极简的迷你loading组件。

* 演示效果

![](https://github.com/xuexiangjys/XUI/blob/master/art/wiki/miniloadingview.png)

* 使用案例

```
<com.xuexiang.xui.widget.progress.loading.MiniLoadingView
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:layout_margin="40dp" />
```

* 属性表: (MiniLoadingView)

属性名 | 类型 | 默认值 | 备注
:-|:-:|:-:|:-
mlv_loading_view_size | dimension | 32dp | loading控件的大小
mlv_loading_view_color | color | Color.WHITE | loading控件的颜色

