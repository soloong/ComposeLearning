# ComposeLearning

[简体中文](README.md) · **English**

Twelve Android examples in Kotlin and Jetpack Compose. Follow a touch from the first pointer event to the pixels on screen, then explore how the same ideas drive a page curl, a rotating menu and a reorderable grid.

[Gallery](#gallery) · [Example index](#example-index) · [Run the project](#run-the-project) · [Learning path](#learning-path) · [MIT License](LICENSE)

## Gallery

I wrote about these experiments on [Juejin as 时光少年](https://juejin.cn/user/923245500710296/posts). Each preview links to the Kotlin implementation and the original article in Chinese. Start with the grid for a complete drag interaction, or compare the spotlight and scratch card to see how two gestures produce different drawing effects.

| Page curl | Rotating menu |
| :---: | :---: |
| <img src="fire_157.gif" width="240" alt="Page curl"> | <img src="fire_161.gif" width="240" alt="Rotating menu"> |
| [BookActivity.kt](app/src/main/java/com/example/compose/BookActivity.kt) · [Drawing a page turn](https://juejin.cn/post/7363499693118930984) | [CircleBox.kt](app/src/main/java/com/example/compose/CircleBox.kt) · [Building a rotating menu](https://juejin.cn/post/7359757993732472847) |

| Long-press to reorder | List header and footer |
| :---: | :---: |
| <img src="docs/previews/grid.gif" width="220" alt="Long-press to reorder"> | <img src="docs/previews/header-footer.gif" width="220" alt="List header and footer"> |
| [DragAndDropActivity.kt](app/src/main/java/com/example/compose/DragAndDropActivity.kt) · [Reordering a grid](https://juejin.cn/post/7371373024241762323) | [SwipeRefreshActivity.kt](app/src/main/java/com/example/compose/SwipeRefreshActivity.kt) · [Adding a header and footer to a list](https://juejin.cn/post/7393304744696070153) |

| Spotlight | Scratch card |
| :---: | :---: |
| <img src="docs/previews/spotlight.gif" width="180" alt="Spotlight"> | <img src="docs/previews/scratch.gif" width="180" alt="Scratch card"> |
| [MainActivity.kt](app/src/main/java/com/example/compose/MainActivity.kt) · [Exploring Jetpack Compose](https://juejin.cn/post/7356437111601758218) | [GuaguaCardActivity.kt](app/src/main/java/com/example/compose/GuaguaCardActivity.kt) · [Exploring Jetpack Compose](https://juejin.cn/post/7356437111601758218) |

| Tabs and paging | Animated placement |
| :---: | :---: |
| <img src="docs/previews/tabs.gif" width="165" alt="Tabs and paging"> | <img src="docs/previews/offset.gif" width="165" alt="Animated placement"> |
| [TabActivity.kt](app/src/main/java/com/example/compose/TabActivity.kt) · [Exploring Jetpack Compose](https://juejin.cn/post/7356437111601758218) | [AnimationActivity.kt](app/src/main/java/com/example/compose/AnimationActivity.kt) · [Exploring Jetpack Compose](https://juejin.cn/post/7356437111601758218) |

The previews come from the author's demos. The list article shows several data sizes. This checkout uses six rows (`0..5`) in `SwipeRefreshActivity`. Change the range to `0..24` to try a longer list and compare how the header and footer move when the list reaches each end.

## Example index

Open a source file from the first column. For activities marked **Explicit**, use Android Studio or ADB as described below.

| Example | What to try | Launch |
| --- | --- | --- |
| [Page curl](app/src/main/java/com/example/compose/BookActivity.kt) | Drag from the top, middle and bottom of the right edge. Compare the Bézier curves and clipping paths. | Launcher |
| [Rotating menu](app/src/main/java/com/example/compose/CircleMenuActivity.kt) | Drag around the circle and see how each angle becomes a child position. | Launcher |
| [Scratch card](app/src/main/java/com/example/compose/GuaguaCardActivity.kt) | Swipe across the mask to see how the gesture path clears an offscreen layer. | Launcher |
| [Reorderable grid](app/src/main/java/com/example/compose/DragAndDropActivity.kt) | Long-press a tile and drag it across cells. Watch the adjacent items move. | Launcher |
| [Pull to refresh and load more](app/src/main/java/com/example/compose/SwipeRefreshActivity.kt) | Keep dragging at either end of the list to see how the header, footer and list share scroll distance. | Launcher |
| [Collapsing app bar](app/src/main/java/com/example/compose/LazyListActivity.kt) | Scroll to see `exitUntilCollapsedScrollBehavior` collapse the title area. | Launcher |
| [Pinned app bar](app/src/main/java/com/example/compose/PinnedActivityActivity.kt) | Compare the position of the bar with `pinnedScrollBehavior`. | Launcher |
| [Press state and drawing](app/src/main/java/com/example/compose/TextFiledActivity.kt) | Inspect the `ClickMe` interaction and drawing logic. The text field examples are commented out. | Launcher |
| [Spotlight](app/src/main/java/com/example/compose/MainActivity.kt) | Press and drag to move the transparent center of the radial gradient. | Explicit |
| [Animated placement](app/src/main/java/com/example/compose/AnimationActivity.kt) | Tap to switch targets and compare the current animated offset with its destination. | Explicit |
| [Tabs and paging](app/src/main/java/com/example/compose/TabActivity.kt) | Tap a tab or swipe between pages while tracking `PagerState`. | Explicit |
| [Touch dispatch](app/src/main/java/com/example/compose/TouchEventActivity.kt) | Trace events through `dispatchTouchEvent` in the Android View container and into Compose. | Explicit |

## Run the project

### 1. Prepare the environment

Open the directory containing `settings.gradle.kts` in Android Studio. Use JDK 17 for Gradle and install Android SDK Platform 34 through SDK Manager. Use an emulator or a device running Android 7.0 (API 24) or later.

```sh
git clone https://github.com/soloong/ComposeLearning.git
cd ComposeLearning
```

### 2. Check these settings before syncing

- **Local SDK** — The repository includes `local.properties`. Set `sdk.dir` to your own SDK location or let Android Studio regenerate the file locally. Keep personal paths out of your commits.
- **Foundation** — The [app build script](app/build.gradle.kts) uses `libs.androidx.foundation`. This alias is missing from the [version catalog](gradle/libs.versions.toml). Add the following line under `[libraries]` and sync Gradle. The Compose BOM supplies the version.

```toml
androidx-foundation = { module = "androidx.compose.foundation:foundation" }
```

### 3. Build and install

Select the `app` configuration and your device in Android Studio, or run these commands from the project root. The first build downloads Gradle and its dependencies.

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

The debug APK is written to `app/build/outputs/apk/debug/app-debug.apk`. Skip `installDebug` if you only need the APK.

### 4. Launch a specific example

Eight activities in [AndroidManifest.xml](app/src/main/AndroidManifest.xml) declare `LAUNCHER` and share one name and icon. If you see several identical icons, select **Run → Edit Configurations → app → Launch → Specified Activity** in Android Studio and choose a class.

After installation, you can also open the page curl, rotating menu or spotlight directly with ADB.

```sh
adb devices
adb shell am start -n com.example.compose/.BookActivity
adb shell am start -n com.example.compose/.CircleMenuActivity
adb shell am start -n com.example.compose/.MainActivity
```

Replace the class name for other examples. Keep the exact spellings `TextFiledActivity` and `PinnedActivityActivity`. With several devices connected, add `-s DEVICE_SERIAL` after `adb`.

## Learning path

### Follow a touch into the drawing code

Search for `pointerOffset` in [MainActivity](app/src/main/java/com/example/compose/MainActivity.kt). It starts at the center, jumps to the touch point on press and accumulates movement during a drag. `Brush.radialGradient` uses it to position the transparent center. Try changing the radius from `120.dp` to `60.dp`.

Compare this with the [scratch card](app/src/main/java/com/example/compose/GuaguaCardActivity.kt). The spotlight remembers one position, so the previous area goes dark again. The scratch card keeps a `Path`. In `ScrapeLayer.draw`, follow `saveLayer` and `BlendMode.Clear` to see how the mask is removed while the image underneath stays intact.

### Separate selection from motion

In [TabActivity](app/src/main/java/com/example/compose/TabActivity.kt), tap a distant tab, then swipe back one page. Track `animateScrollToPage`, `currentPage` and `isScrollInProgress` to see when the selected tab changes.

[AnimationActivity](app/src/main/java/com/example/compose/AnimationActivity.kt) isolates the idea with a moving square. A tap sets the destination immediately. `animateIntOffsetAsState` supplies intermediate positions. Compare the two branches of `isLookingAhead` to see which value is used for layout prediction and which for placement.

### Place children around a circle

[CircleMenuActivity](app/src/main/java/com/example/compose/CircleMenuActivity.kt) supplies the items. [CircleBox](app/src/main/java/com/example/compose/CircleBox.kt) measures and places them. Start at `circleBoxMeasurePolicy` and follow `cos` and `sin`. Why subtract half the width and height of each child? Try reducing the menu from seven items to four and check the spacing.

### Compare two kinds of dragging

- **Reordering data** — Follow the long press from [DraggableGrid](app/src/main/java/com/example/compose/DraggableGrid.kt) through [GridDragDropState](app/src/main/java/com/example/compose/GridDragDropState.kt) to `onMove` in [DragAndDropActivity](app/src/main/java/com/example/compose/DragAndDropActivity.kt). Watch the source and target indices become a new list order.
- **Sharing scroll distance** — Compare `onPreScroll` and `onPostScroll` in [SwipeRefreshActivity](app/src/main/java/com/example/compose/SwipeRefreshActivity.kt). Begin dragging at the top, middle and bottom of the list. Which layer consumes the movement first?

### Trace a page curl

Start with `BookPager` in [BookActivity](app/src/main/java/com/example/compose/BookActivity.kt). Follow the starting point, drag state, `foldPath` and `clipPath` for one corner, then compare the opposite corner. [BookCanvasActivity](app/src/main/java/com/example/compose/BookCanvasActivity.kt) offers a second implementation to read. It is not registered in the manifest.

## Project versions

| Setting | Value |
| --- | --- |
| Gradle Wrapper / Android Gradle Plugin | 8.3 / 8.1.0-rc01 |
| Kotlin / Compose Compiler | 1.9.0 / 1.5.1 |
| Compose BOM | 2023.08.00 |
| minSdk / compileSdk / targetSdk | 24 / 34 / 34 |

See the [Gradle wrapper](gradle/wrapper/gradle-wrapper.properties), [version catalog](gradle/libs.versions.toml) and [app module](app/build.gradle.kts).

## References and license

- [The author's Juejin articles in Chinese](https://juejin.cn/user/923245500710296/posts)
- [AndroidX grid drag-and-drop demo](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:compose/foundation/foundation/integration-tests/foundation-demos/src/main/java/androidx/compose/foundation/demos/LazyGridDragAndDropDemo.kt), referenced in the grid example.

The original code and documentation are available under the [MIT License](LICENSE). Personal and commercial use, modification and distribution are permitted. Retain the copyright and permission notices in copies or substantial portions of the software. The software is provided as is, without warranty.

Third-party code, dependencies and assets retain their own licenses. Check permissions separately before reusing images, sample text or other media.
