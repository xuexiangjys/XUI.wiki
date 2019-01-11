> 弹出窗是Android中非常重要的组件，它可以给用户予以信息提示、选择，增强用户交互体验。

### XUIPopup

> 包括简单的自定义布局的XUIPopup以及内嵌ListView的XUIListPopup和XUISimplePopup。可定义向上弹出和向下弹出，并且弹出的指示箭头是自适应的。

* 演示效果

#### 常用方法

1.XUIPopup
* 设置自定义布局：setContentView(View root)
* 设置弹窗弹出的动画：setAnimStyle(int animStyle)
* 设置消失的监听：setOnDismissListener(PopupWindow.OnDismissListener listener)
* 设置弹出的方向：setPreferredDirection(int preferredDirection)

2.XUIListPopup
* 创建弹窗：

    ```
    T create(int width, int maxHeight, AdapterView.OnItemClickListener onItemClickListener)
    T create(int width, int maxHeight)
    T create(int width)
    ```
* 设置是否有分割线：T setHasDivider(boolean hasDivider)
* 设置分割线的资源：T setDivider(Drawable divider)
* 设置分割线的高度：T setDividerHeight(int dividerHeight)

3.XUISimplePopup
* 设置条目点击监听：T setOnPopupItemClickListener(final OnPopupItemClickListener onItemClickListener)
* 向下显示：showDown(View v)
* 向上显示：showUp(View v)

### EasyPopup

> 对系统的PopupWindow进行的简单代理封装，方便PopupWindow的自定义和操作，支持上、下、左、右4种弹出位置。自定义的PopupWindow可继承BaseCustomPopup轻松实现。

#### 常用方法

* 设置自定义布局内容

    ```
    T setContentView(View contentView)；
    T setContentView(int layoutId)；
    T setContentView(View contentView, int width, int height)
    ```
* 设置宽高

    ```
    T setWidth(int width)；
    T setHeight(int height)；
    ```
* 设置显示的对齐方式

    ```
    T setVerticalGravity(@VerticalGravity int verticalGravity)；
    T setHorizontalGravity(@VerticalGravity int horizontalGravity)；
    ```
* 设置动画的样式

    ```
    T setAnimationStyle(@StyleRes int animationStyle)；
    ```
* 设置是否可以点击PopupWindow之外的地方dismiss

    ```
    T setFocusAndOutsideEnable(boolean focusAndOutsideEnable)
    ```
* 设置监听

    ```
    T setOnDismissListener(PopupWindow.OnDismissListener listener)
    T setOnAttachedWindowListener(OnAttachedWindowListener listener)
    ```
* 弹窗显示

（1）相对anchor view显示：
```
void showAtAnchorView(@NonNull View anchor, @VerticalGravity final int vertGravity, @HorizontalGravity int horizGravity, int x, int y)；
```
（2）PopupWindow自带的显示方法：
```
void showAsDropDown(View anchor, int offsetX, int offsetY)；
```

### ViewTooltip

> 控件提示弹出窗，可自定义弹出的位置，持续时间以及样式。

* 演示效果

#### 常用方法

* 创建并设置提示控件依附的View：ViewTooltip on(final View view)
* 设置提示显示的相对位置：position(Position position)
* 设置自定义提示布局：customView(View customView)
* 设置提示持续的时间：duration(long duration)
* 设置提示框的背景颜色：color(int color)
* 设置显示和隐藏的监听：

    ```
    onDisplay(ListenerDisplay listener)；
    onHide(ListenerHide listener)；
    ```
* 设置间隔的距离：padding(int left, int top, int right, int bottom)
* 设置显示和隐藏的动画：animation(TooltipAnimation tooltipAnimation)
* 设置提示的文字：text(String text)
* 设置圆角的角度：corner(int corner)
* 设置提示文字的颜色：textColor(int textColor)
* 设置提示文字的字体大小：textSize(int unit, float textSize)
* 设置是否点击隐藏：clickToHide(boolean clickToHide)
