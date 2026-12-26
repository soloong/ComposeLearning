# ComposeLearning

**简体中文** · [English](README.en.md)

用 Kotlin 和 Jetpack Compose 实现一组可以动手拆解的 Android 交互示例。从拖动一束光开始，逐步理解手势、状态、测量和绘制如何配合，再尝试仿真翻书、环形菜单、网格排序和上下拉刷新。

[效果预览](#效果预览) · [示例索引](#示例索引) · [运行项目](#运行项目) · [学习路线](#学习路线) · [掘金文章](https://juejin.cn/user/923245500710296/posts) · [MIT License](LICENSE)

## 效果预览

这些示例来自我在[掘金「时光少年」](https://juejin.cn/user/923245500710296/posts)记录的 Compose 实践。每张动图下方都附有源码和对应原文。想先看一个完整的交互，可以从网格拖拽开始。想了解绘制过程，可以先对照手电筒和刮刮卡。

| 仿真翻书 | 环形旋转菜单 |
| :---: | :---: |
| <img src="fire_157.gif" width="240" alt="仿真翻书"> | <img src="fire_161.gif" width="240" alt="环形旋转菜单"> |
| [BookActivity.kt](app/src/main/java/com/example/compose/BookActivity.kt) · [Compose UI 绘制翻页效果实践](https://juejin.cn/post/7363499693118930984) | [CircleBox.kt](app/src/main/java/com/example/compose/CircleBox.kt) · [Compose 环形旋转菜单](https://juejin.cn/post/7359757993732472847) |

| 长按拖拽排序 | 列表页头与页尾 |
| :---: | :---: |
| <img src="docs/previews/grid.gif" width="220" alt="长按拖拽排序"> | <img src="docs/previews/header-footer.gif" width="220" alt="列表页头与页尾"> |
| [DragAndDropActivity.kt](app/src/main/java/com/example/compose/DragAndDropActivity.kt) · [Compose 宫格拖拽效果实现](https://juejin.cn/post/7371373024241762323) | [SwipeRefreshActivity.kt](app/src/main/java/com/example/compose/SwipeRefreshActivity.kt) · [Compose 为列表添加 Header 和 Footer](https://juejin.cn/post/7393304744696070153) |

| 手电筒遮罩 | 刮刮卡 |
| :---: | :---: |
| <img src="docs/previews/spotlight.gif" width="180" alt="手电筒遮罩"> | <img src="docs/previews/scratch.gif" width="180" alt="刮刮卡"> |
| [MainActivity.kt](app/src/main/java/com/example/compose/MainActivity.kt) · [Android Jetpack Compose 开发体验](https://juejin.cn/post/7356437111601758218) | [GuaguaCardActivity.kt](app/src/main/java/com/example/compose/GuaguaCardActivity.kt) · [Android Jetpack Compose 开发体验](https://juejin.cn/post/7356437111601758218) |

| 标签与分页联动 | 布局位移动画 |
| :---: | :---: |
| <img src="docs/previews/tabs.gif" width="165" alt="标签与分页联动"> | <img src="docs/previews/offset.gif" width="165" alt="布局位移动画"> |
| [TabActivity.kt](app/src/main/java/com/example/compose/TabActivity.kt) · [Android Jetpack Compose 开发体验](https://juejin.cn/post/7356437111601758218) | [AnimationActivity.kt](app/src/main/java/com/example/compose/AnimationActivity.kt) · [Android Jetpack Compose 开发体验](https://juejin.cn/post/7356437111601758218) |

动图来自作者的演示记录。列表原文展示了不同数据量下的滚动效果，仓库里的 `SwipeRefreshActivity` 当前使用 `0..5` 共六项。要复现长列表，可把范围改为 `0..24`，再比较列表滚到边界前后页头和页尾的位移。

## 示例索引

点击左侧示例名可直接阅读源码。最后一列标明如何打开页面。标为「指定启动」的页面可通过 Android Studio 或下方 ADB 命令打开。

| 示例 | 可以观察什么 | 启动方式 |
| --- | --- | --- |
| [仿真翻书](app/src/main/java/com/example/compose/BookActivity.kt) | 从右上、中部和右下拖动，比较贝塞尔曲线、折痕和裁剪区域 | 桌面图标 |
| [环形菜单](app/src/main/java/com/example/compose/CircleMenuActivity.kt) | 拖动菜单，观察自定义布局如何把角度换算成每个子项的位置 | 桌面图标 |
| [刮刮卡](app/src/main/java/com/example/compose/GuaguaCardActivity.kt) | 手指滑过遮罩时，跟踪触摸路径和离屏图层的绘制 | 桌面图标 |
| [网格拖拽排序](app/src/main/java/com/example/compose/DragAndDropActivity.kt) | 长按后跨格拖动，观察列表顺序、拖动项和周围项的位移动画 | 桌面图标 |
| [下拉刷新与上拉加载](app/src/main/java/com/example/compose/SwipeRefreshActivity.kt) | 在列表两端继续拖动，观察页头、页尾和列表怎样分配滚动距离 | 桌面图标 |
| [折叠标题栏](app/src/main/java/com/example/compose/LazyListActivity.kt) | 滚动列表，观察 `exitUntilCollapsedScrollBehavior` 如何收起标题栏 | 桌面图标 |
| [固定标题栏](app/src/main/java/com/example/compose/PinnedActivityActivity.kt) | 对比 `pinnedScrollBehavior` 下标题栏的位置 | 桌面图标 |
| [按压状态与绘制](app/src/main/java/com/example/compose/TextFiledActivity.kt) | 从 `ClickMe` 阅读交互状态和绘制逻辑，文件中还保留了注释掉的输入框示例 | 桌面图标 |
| [聚光灯遮罩](app/src/main/java/com/example/compose/MainActivity.kt) | 按下并拖动，观察径向渐变的透明中心如何跟随手指 | 指定启动 |
| [位移动画](app/src/main/java/com/example/compose/AnimationActivity.kt) | 点击切换目标位置，对比动画中间值和布局目标值 | 指定启动 |
| [标签与分页联动](app/src/main/java/com/example/compose/TabActivity.kt) | 点击标签或滑动页面，跟踪 `PagerState` 的变化 | 指定启动 |
| [触摸事件分发](app/src/main/java/com/example/compose/TouchEventActivity.kt) | 从 `dispatchTouchEvent` 跟踪 Android View 容器与 Compose 的事件处理 | 指定启动 |

## 运行项目

### 1. 准备环境

使用 Android Studio 打开包含 `settings.gradle.kts` 的仓库根目录。建议将 Gradle JDK 设为 17，并在 SDK Manager 中安装 Android SDK Platform 34。准备一台 Android 7.0（API 24）或更高版本的设备或模拟器。

```sh
git clone https://github.com/soloong/ComposeLearning.git
cd ComposeLearning
```

### 2. 首次同步前检查

- **SDK 路径**。仓库中已有 `local.properties`。确认其中的 `sdk.dir` 指向本机 Android SDK，或让 Android Studio 在本地重新生成该文件。提交代码时请排除个人路径的改动。
- **Foundation 依赖**。[应用构建脚本](app/build.gradle.kts) 使用了 `libs.androidx.foundation`，当前[版本目录](gradle/libs.versions.toml) 缺少该别名。在 `[libraries]` 下加入这一行，再执行 Gradle Sync。版本由项目已引入的 Compose BOM 管理。

```toml
androidx-foundation = { module = "androidx.compose.foundation:foundation" }
```

### 3. 构建并安装

在 Android Studio 中选择 `app` 和目标设备后运行，或在项目根目录执行以下命令。首次构建需要联网下载 Gradle 和依赖。

**macOS / Linux**

```sh
sh gradlew :app:assembleDebug
sh gradlew :app:installDebug
```

**Windows PowerShell**

```powershell
.\gradlew.bat :app:assembleDebug
.\gradlew.bat :app:installDebug
```

构建成功后，调试包位于 `app/build/outputs/apk/debug/app-debug.apk`。仅构建 APK 时可以跳过 `installDebug`。

### 4. 直接打开某个示例

[AndroidManifest.xml](app/src/main/AndroidManifest.xml) 中有八个 Activity 声明了 `LAUNCHER`，且使用相同的应用名称和图标。安装后可能看到多个同名入口。要准确打开某一页，可以在 Android Studio 的 **Run → Edit Configurations → app → Launch** 中选择 **Specified Activity**，再选择目标类。

也可以在安装后使用 ADB。以下命令分别打开翻书、环形菜单和聚光灯。

```sh
adb devices
adb shell am start -n com.example.compose/.BookActivity
adb shell am start -n com.example.compose/.CircleMenuActivity
adb shell am start -n com.example.compose/.MainActivity
```

其他示例只需替换最后的类名。请按源码中的拼写使用 `TextFiledActivity` 和 `PinnedActivityActivity`。连接多台设备时，在 `adb` 后加 `-s 设备序列号`。

## 学习路线

### 先看一次触摸如何改变画面

在 [MainActivity](app/src/main/java/com/example/compose/MainActivity.kt) 中搜索 `pointerOffset`。布局完成时它指向画面中心，按下时更新为触点，拖动时累加位移。最后，`Brush.radialGradient` 用它决定透明区域的中心。

**动手试试**　把渐变半径从 `120.dp` 改为 `60.dp`，再比较只按下和连续拖动时的效果。

**和刮刮卡对照**　手电筒只需记住当前触点，手指移开后，原来的区域会重新变暗。[刮刮卡](app/src/main/java/com/example/compose/GuaguaCardActivity.kt) 则用 `Path` 保留画过的轨迹。沿着 `ScrapeLayer.draw` 找到 `saveLayer` 和 `BlendMode.Clear`，观察遮罩层如何被擦除，底下的图片仍然保留。

### 分清页面选择和动画位置

在 [TabActivity](app/src/main/java/com/example/compose/TabActivity.kt) 中，先点击一个相隔较远的标签，再用手指滑回上一页。观察 `animateScrollToPage`、`currentPage` 和 `isScrollInProgress` 在两种操作下的变化，理解标签选中态为何需要跟随分页状态。

[AnimationActivity](app/src/main/java/com/example/compose/AnimationActivity.kt) 把同一问题缩小到一个方块。点击后，目标位置立即改变，`animateIntOffsetAsState` 逐帧给出中间位置。对比 `isLookingAhead` 的两个分支，看看布局预测和实际放置各用哪个值。

### 再看自定义布局如何安排子项

[CircleMenuActivity](app/src/main/java/com/example/compose/CircleMenuActivity.kt) 提供菜单数据，[CircleBox](app/src/main/java/com/example/compose/CircleBox.kt) 负责测量和放置。先找到 `circleBoxMeasurePolicy`，再看 `cos` 和 `sin` 如何计算子项中心，以及为什么放置前要减去子项宽高的一半。

**动手试试**　把七个菜单项减为四个，观察间距是否仍然均匀。

### 对比两类拖动

- **改变数据顺序**。从 [DraggableGrid](app/src/main/java/com/example/compose/DraggableGrid.kt) 的长按手势进入 [GridDragDropState](app/src/main/java/com/example/compose/GridDragDropState.kt)，再回到 [DragAndDropActivity](app/src/main/java/com/example/compose/DragAndDropActivity.kt) 的 `onMove`，看索引如何变成新的列表顺序。
- **分配滚动距离**。在 [SwipeRefreshActivity](app/src/main/java/com/example/compose/SwipeRefreshActivity.kt) 中对照 `onPreScroll` 和 `onPostScroll`。分别从列表顶部、中间和底部开始拖动，记录哪一层先消费位移。

### 最后拆解翻书效果

从 [BookActivity](app/src/main/java/com/example/compose/BookActivity.kt) 的 `BookPager` 开始，依次跟踪手势起点、拖动状态、`foldPath` 和 `clipPath`。先只看一个角的拖动分支，再对照另一个角的路径计算。[BookCanvasActivity](app/src/main/java/com/example/compose/BookCanvasActivity.kt) 可供对照阅读，当前未在清单中注册。

## 项目版本

| 配置 | 仓库中的值 |
| --- | --- |
| Gradle Wrapper / Android Gradle Plugin | 8.3 / 8.1.0-rc01 |
| Kotlin / Compose Compiler | 1.9.0 / 1.5.1 |
| Compose BOM | 2023.08.00 |
| minSdk / compileSdk / targetSdk | 24 / 34 / 34 |

版本来源见 [Gradle Wrapper](gradle/wrapper/gradle-wrapper.properties)、[版本目录](gradle/libs.versions.toml) 和 [app 模块](app/build.gradle.kts)。

## 参考与许可

- [作者的掘金文章](https://juejin.cn/user/923245500710296/posts)
- [AndroidX 网格拖拽示例](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:compose/foundation/foundation/integration-tests/foundation-demos/src/main/java/androidx/compose/foundation/demos/LazyGridDragAndDropDemo.kt)，见网格示例中的来源注释。

本项目的原创代码和文档采用 [MIT License](LICENSE)，允许个人和商业使用、修改及分发。分发软件副本或其重要部分时，请保留版权声明和许可声明。软件按原样提供，不附带担保。

第三方代码、依赖及素材遵循各自的许可。复用示例中的图片、文字或其他素材前，请单独确认其授权范围。
