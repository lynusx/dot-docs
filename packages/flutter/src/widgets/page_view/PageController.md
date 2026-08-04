---
title: PageController
slug: PageController-class
---

A controller for [PageView].

A page controller lets you manipulate which page is visible in a [PageView]. In addition to being able to control the pixel offset of the content inside the [PageView], a [PageController] also lets you control the offset in terms of pages, which are increments of the viewport size.

See also:

- [PageView], which is the widget this object controls.

{@tool snippet}

This widget introduces a [MaterialApp], [Scaffold] and [PageView] with two pages using the default constructor. Both pages contain an [ElevatedButton] allowing you to animate the [PageView] using a [PageController].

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

Creates a page controller.

## 实例属性

### initialPage
The page to show when first creating the [PageView].

### keepPage
Save the current [page] with [PageStorage] and restore it if this controller's scrollable is recreated.

If this property is set to false, the current [page] is never saved and [initialPage] is always used to initialize the scroll offset. If true (the default), the initial page is used the first time the controller's scrollable is created, since there's isn't a page to restore yet. Subsequently the saved page is restored and [initialPage] is ignored.

See also:

- [PageStorageKey], which should be used when more than one scrollable appears in the same route, to distinguish the [PageStorage] locations used to save scroll offsets.

### page
no setter
The current page displayed in the controlled [PageView].

There are circumstances that this [PageController] can't know the current page. Reading [page] will throw an [AssertionError] in the following cases:

1. No [PageView] is currently using this [PageController]. Once a [PageView] starts using this [PageController], the new [page] position will be derived:

- First, based on the attached [PageView]'s [BuildContext] and the position saved at that context's [PageStorage] if [keepPage] is true.
- Second, from the [PageController]'s [initialPage].

2. More than one [PageView] using the same [PageController].

The [hasClients] property can be used to check if a [PageView] is attached prior to accessing [page].

### viewportFraction
{@template flutter.widgets.pageview.viewportFraction}
The fraction of the viewport that each page should occupy.

Defaults to 1.0, which means each page fills the viewport in the scrolling direction.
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

Animates the controlled [PageView] from the current page to the given page.

The animation lasts for the given duration and follows the given curve. The returned [Future] resolves when the animation completes.

### jumpToPage

```dart
void jumpToPage(int page)
```

Changes which page is displayed in the controlled [PageView].

Jumps the page position from its current value to the given value, without animation, and without checking if the new value is in range.

### nextPage

```dart
Future<void> nextPage({
  required Duration duration,
  required Curve curve,
})
```

Animates the controlled [PageView] to the next page.

The animation lasts for the given duration and follows the given curve. The returned [Future] resolves when the animation completes.

### previousPage

```dart
Future<void> previousPage({
  required Duration duration,
  required Curve curve,
})
```

Animates the controlled [PageView] to the previous page.

The animation lasts for the given duration and follows the given curve. The returned [Future] resolves when the animation completes.

