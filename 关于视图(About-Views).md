# 关于视图

视图是构建用户界面的基础。通常不会仅通过使用一个视图来显示你的内容，你更有可能使用多个视图，从简单的按钮和文本标签，到更复杂的视图如表视图、选择器视图和滚动条视图。每个视图都与用户交互有关，。通过在视图上再建立视图，你会得到一个视图层次结构。

![](https://github.com/lalaluan/UIKit-User-Interface-Catalog/blob/master/%E5%9B%BE%E7%89%87/windowlayers_world_clock_2x.png)

#### 目的
    视图允许用户：
		体验应用内容 
		在app的各个界面间切换 
#### 实现

视图继承了[UIView](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIView_Class/index.html#//apple_ref/occ/cl/UIView)类，详细内容在[UIView Class Reference](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIView_Class/index.html#//apple_ref/doc/uid/TP40006816)中。

####配置

在Interface Builder中对视图进行配置，可以在属性检查器中找到视图的配置部分。一些配置无法通过属性检查器进行，所以你必须通过编写代码实现。您也可以通过编程设置其他配置。

![](https://github.com/lalaluan/UIKit-User-Interface-Catalog/blob/master/%E5%9B%BE%E7%89%87/uiview_attributes_inspector_plain_2x.png)


<br>
###视图内容

UIKit中的视图，都是基类UIView的子类。例如，UIKit中有专门用于呈现图像，文本，以及其他类型的内容的视图。如果预定义的视图不能满足你的需求，也可以定义自定义视图，你可以自己定义视图的绘制以及事件处理方式。
在一个视图的边界发生变化时，可以使用模式（contentMode）确定视图中内容的排布方式。此属性经常被用来实现可调整大小的控制。你可以使用这个属性来指定内容的缩放或将内容固定在视图中的特定点上，而不需要每次在边界改变时重新对这些内容进行绘制。
标签（标签）域是一个整数，你可以用它来区分开app中的不同视图对象。

![](https://github.com/lalaluan/UIKit-User-Interface-Catalog/blob/master/%E5%9B%BE%E7%89%87/uiview_attributes_inspector_group-layout_tagging.png)

<br>
###视图的行为

默认情况下，用户交互启用（userInteractionEnabled）选项被选中，这意味着，用户事件-诸如触摸和键盘敲击－能被正确地传递到视图。当该复选框未被选中，对该视图进行操作的事件将被忽略，并会从事件队列中被删除。
多重触摸（multipleTouchEnabled）复选框默认情况下未选中状态，这意味着视图被多点触摸时只有第一个触摸事件被接受。多重触摸被选中时，所有的触摸都将被放入事件队列并被视图接收。


视图有一些与绘制相关的属性：


		不透明（opaque）复选框告诉绘图系统如何绘制显示视图。如果选中，绘图系统回使视图完全不透明，这使得绘图系统对视图进行细致的描绘。如果没有选择，绘图系统将按照与其他内容相同的标准对视图进行绘制。如果你的视图是完全或部分透明的，你应该总是禁用此复选框。 
		如果隐藏（hidden）复选框被选中，视图从窗口中消失，并且不接收输入事件。 
		当清空图形环境（clearsContextBeforeDrawing）复选框被选中，绘制该视图之前绘制缓冲区自动清空，这样窗口将会呈现片刻的黑色。这种行为确保这个视图的内容被重新绘制的时候，不会出现缓冲区遗留的图像。 
		选中剪辑子视图（clipsToBounds）复选框会导致子视图超出视图的边界的部分被裁剪。如果未选中，其子视图帧超出视图的可视范围不被裁剪。 
		如果自动调整子视图（autoresizesSubviews）复选框被选中，当视图的边界发生变化时，视图会自动调整子视图的大小。

<br>
###视图外观

####背景颜色和Alpha
调整Alpha（alpha）字段将会改变整个视图的透明度。此值的范围为0.0（透明）到1.0（不透明）。设置视图的α值不会对相关的子视图造成影响。
背景（backgroundColor）字段可以选择一种颜色来填充整个视图画面。背景颜色出现在视图中的所有其他内容的底层。



####外观代理

您可以使用外观代理来为某个视图类的所有实例设置属性。例如，如果你想使应用程序的所有滑块的轨道具有某个最小的色度，你可以发送一个消息给滑块的外观代理来完成设置。
有两种方法可以自定义对象的外观：一张对所有实例有效，另一种对包含在容器类对象中的对象有效。
		要自定义类的所有实例的外观，用appearance来获得该类的外观代理。
	.	[UISliderappearance] setMinimumTrackTintColor：[UIColor greenColor]];
		   
		要自定义某个被容器对象包含的对象的外观，或定义处在某个类层次结构中的对象时，您可以使用appearanceWhenContainedIn：获取该类的外观代理。
	.	[UISlider appearanceWhenContainedIn：[UIView class]，nil]
	.	            setMinimumTrackTintColor：[UIColor greenColor]];
		   

> 注意
你不能使用UIView的tintColor属性的外观代理。有关使用tintColor的详细信息，请参阅tintColor。

####色调颜色

视图的tintColor属性可以用来指定视图中关键元素的颜色。每个UIView的子类都可以通过tintColor定义自己的外观和行为。例如，可以决定步进图标的轮廓，分割线，以及图标的颜色：


tintColor属性可以简单快捷地为你的app中的视图设置理想的颜色。为某个视图设置tint color属性，那么该视图的子类也会继承该属性。但是，您可以通过重写的方式手动覆盖那些子类的tint color属性。换句话说，如果视图没有设着tint color属性，那么视图将继承它的父类的色调的颜色。如果视图层次中最高级别的类没有定义该属性，则使用默认的颜色，蓝色。

####模板图片

在iOS7中，您可以在app中选择将任何图像作为模板或模板图像。当您选择把某张图片作为模板，系统会忽略图像的颜色信息，并基于图像的α值创建一个模版（当图像的α值小于1.0时，会被当作完全透明处理） 。此模板可以使用tintColor重新着色，这样就能与用户界面的其他部分的颜色色调和谐匹配。
默认情况下，图像（UIImage）是通过UIImageRenderingModeAutomatic来创建的。如果你在图像上设置了UIImageRenderingModeAutomatic，它将被视为模板或原件。某些UIKit的元素，包括导航栏，标签栏，工具栏，分段控制器，自动把自己的前景图像设置为为模板，把他们的背景图像作为原件处理。其它元素，如图像视图和Web视图，把自己的图像作为原件。如果你想使图像在任何情况下都被设为模版，可以通过设置UIImageRenderingModeAlwaysTemplate 来实现；如果你想使你的图像总是被视为原件，可以通过设置UIImageRenderingModeAlwaysOriginal来实现。
要指定图像的渲染模式，首先创建一个标准的图像，然后调用图像的imageWithRenderingMode：方法。
	.	* UIImage *myImage = [UIImage imageNamed：@“myImageFile.png”];
	.	myImage = [myImage imageWithRenderingMode：UIImageRenderingModeAlwaysTemplate];

<br>
###使用视图的自动布局功能

自动布局系统允许您为户界面元素设置布局约束,比如视图和控制。约束表示的用户界面元素之间的关系。您可以选择某个元素或者元素组，然后在Interface Builder右下角的菜单中选择选项来创建自动布局约束。
自动布局包含两类约束：固定和对齐。通过固定定义的约束是基于特定的数值或者数值范围的。有些定义了控件本身的属性（比如宽度），而其他的定义了与其它元素之间的关系（比如相对水平距离）。下表描述了在自动布局菜单每组约束的功能：

![](https://github.com/lalaluan/UIKit-User-Interface-Catalog/blob/master/%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202016-03-29%20%E4%B8%8A%E5%8D%8811.31.16.png)


固定约束中的常量（constant）属性（除了宽度/高度）可能是相对于关系（relation）属性而言的。这意味着，你可以让某个约束是大于等于或小于等于某个数值的。


欲了解更多信息，请参阅Auto Layout Guide。

<br>
###更好地使用视图
为了对某个元件有更多的了解，选择故事板(storyboard)中的相应对象，然后打开身份监测器(Identity inspector)中的辅助部分。
欲了解更多信息，请参阅Accessibility Programming Guide for iOS。

<br>
###调试视图
当你在调试与视图有关的问题时，注意这个常见的错误：
在设置不透明度时产生了冲突。如果你的视图有一个小于1.0的alpha数值，你不应该将它的不透明(opaque)属性设置为YES。