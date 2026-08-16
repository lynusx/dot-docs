---
title: PageController
slug: PageController-class
---

[PageView] 的控制器。

页面控制器（page controller）可用于控制 [PageView] 中当前显示的是哪个页面。除了可以控制 [PageView] 内容的像素偏移量之外，[PageController] 还可以让你以页面为单位来控制偏移量，页面的增量以视口大小为单位。

另请参阅：

- [PageView]，此对象所控制的组件。

{@tool snippet}

该组件使用默认构造函数，引入了一个包含 [MaterialApp]、[Scaffold] 和带有两个页面的 [PageView]。这两个页面中都包含一个 [ElevatedButton]，可用于借助 [PageController] 为 [PageView] 添加动画效果。

```dart
class MyPageView extends StatefulWidget {
  const MyPageView({super.key});

  @override
  State<MyPageView> createState() => _MyPageViewState();
}

class _MyPageViewState extends State<MyPageView> {
  final PageController _pageController = PageController();

  @override
  void dispose() {
    _pageController.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        body: PageView(
          controller: _pageController,
          children: <Widget>[
            ColoredBox(
              color: Colors.red,
              child: Center(
                child: ElevatedButton(
                  onPressed: () {
                    if (_pageController.hasClients) {
                      _pageController.animateToPage(
                        1,
                        duration: const Duration(milliseconds: 400),
                        curve: Curves.easeInOut,
                      );
                    }
                  },
                  child: const Text('Next'),
                ),
              ),
            ),
            ColoredBox(
              color: Colors.blue,
              child: Center(
                child: ElevatedButton(
                  onPressed: () {
                    if (_pageController.hasClients) {
                      _pageController.animateToPage(
                        0,
                        duration: const Duration(milliseconds: 400),
                        curve: Curves.easeInOut,
                      );
                    }
                  },
                  child: const Text('Previous'),
                ),
              ),
            ),
          ],
        ),
      ),
    );
  }
}
```

{@end-tool}

## 构造函数

### new

```dart
PageController({
  int initialPage = 0,
  bool keepPage = true,
  double viewportFraction = 1.0,
  ScrollControllerCallback? onAttach,
  ScrollControllerCallback? onDetach,
})
```

创建一个页面控制器。

## 实例属性

### initialPage

首次创建 [PageView] 时要显示的页面。

### keepPage

使用 [PageStorage] 保存当前的 [page]，并在该控制器的可滚动组件被重新创建时将其恢复。

如果此属性设为 false，当前的 [page] 永远不会被保存，滚动偏移量将始终使用 [initialPage] 进行初始化。如果为 true（默认值），则在该控制器的可滚动组件首次创建时使用初始页面，因为此时还没有可恢复的页面。此后，已保存的页面会被恢复，并忽略 [initialPage]。

另请参阅：

- [PageStorageKey]，当同一路由中出现多个可滚动组件时，应使用它来区分用于保存滚动偏移量的 [PageStorage] 位置。

### page

无 setter
被控制的 [PageView] 中当前显示的页面。

在某些情况下，此 [PageController] 无法得知当前页面。在以下情况下读取 [page] 会抛出 [AssertionError]：

1. 当前没有 [PageView] 正在使用此 [PageController]。一旦某个 [PageView] 开始使用此 [PageController]，新的 [page] 位置将按以下方式推导：

- 首先，如果 [keepPage] 为 true，则基于已附加的 [PageView] 的 [BuildContext]，以及该 context 的 [PageStorage] 中保存的位置。
- 其次，根据 [PageController] 的 [initialPage]。

2. 有多个 [PageView] 使用同一个 [PageController]。

在访问 [page] 之前，可以使用 [hasClients] 属性来检查是否已附加了某个 [PageView]。

### viewportFraction

{@template flutter.widgets.pageview.viewportFraction}
每个页面应占据视口的比例。

默认值为 1.0，即每个页面在滚动方向上占满整个视口。
{@endtemplate}

## 实例方法

### animateToPage

```dart
Future<void> animateToPage(
  int page, {
  required Duration duration,
  required Curve curve,
})
```

为被控制的 [PageView] 添加动画，使其从当前页面切换到指定页面。

该动画持续给定的时长，并遵循给定的曲线。返回的 [Future] 会在动画完成时 resolve。

### jumpToPage

```dart
void jumpToPage(int page)
```

更改被控制的 [PageView] 中当前显示的页面。

将页面位置从当前值直接跳转到给定值，不带动画，也不检查新值是否在有效范围内。

### nextPage

```dart
Future<void> nextPage({
  required Duration duration,
  required Curve curve,
})
```

为被控制的 [PageView] 添加动画，使其切换到下一个页面。

该动画持续给定的时长，并遵循给定的曲线。返回的 [Future] 会在动画完成时 resolve。

### previousPage

```dart
Future<void> previousPage({
  required Duration duration,
  required Curve curve,
})
```

为被控制的 [PageView] 添加动画，使其切换到上一个页面。

该动画持续给定的时长，并遵循给定的曲线。返回的 [Future] 会在动画完成时 resolve。
