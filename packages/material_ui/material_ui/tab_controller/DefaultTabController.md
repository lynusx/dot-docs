---
title: DefaultTabController
slug: DefaultTabController-class
---

为未显式指定 [TabController] 的后代组件提供 [TabController]。

可在 [Flutter YouTube 频道](https://www.youtube.com/watch?v=POtoEH-5l40)了解 [DefaultTabController] 的更多信息。

[DefaultTabController] 是一个继承型组件，用于在 [TabBar] 或 [TabBarView] 之间共享 [TabController]。当标签栏组件由无状态的父组件创建，或由不同的父组件创建，导致共享显式创建的 [TabController] 不便时，可以使用此组件。

{@animation 700 540 https://flutter.github.io/assets-for-api-docs/assets/material/tabs.mp4}

```dart
class MyDemo extends StatelessWidget {
  const MyDemo({super.key});

  static const List<Tab> myTabs = <Tab>[
    Tab(text: 'LEFT'),
    Tab(text: 'RIGHT'),
  ];

  @override
  Widget build(BuildContext context) {
    return DefaultTabController(
      length: myTabs.length,
      child: Scaffold(
        appBar: AppBar(
          bottom: const TabBar(
            tabs: myTabs,
          ),
        ),
        body: TabBarView(
          children: myTabs.map((Tab tab) {
            final String label = tab.text!.toLowerCase();
            return Center(
              child: Text(
                'This is the $label tab',
                style: const TextStyle(fontSize: 36),
              ),
            );
          }).toList(),
        ),
      ),
    );
  }
}
```

## 构造函数

### new

```dart
const DefaultTabController({
  super.key,
  required int length,
  int initialIndex = 0,
  required Widget child,
  Duration? animationDuration,
})
```

为给定的 [child] 组件创建一个默认标签控制器。

[length] 参数通常大于 1。[length] 必须与 [TabBar.tabs] 和 [TabBarView.children] 的长度一致。

## 静态方法

### maybeOf

```dart
TabController? maybeOf(BuildContext context)
```

包含给定上下文的最近 [DefaultTabController] 实例；如果找不到，则返回空。

<callout-box>

典型用法如下：

```dart
TabController? controller = DefaultTabController.maybeOf(context);
```

</callout-box>

调用此方法会在 [context] 中最近的 [DefaultTabController]（如果存在）上创建一个依赖。

另请参阅：

- [DefaultTabController.of]，与此方法类似，但如果找不到 [DefaultTabController] 祖先则会触发断言。

### of

```dart
TabController of(BuildContext context)
```

包含给定上下文的最近 [DefaultTabController] 实例。

如果找不到该实例，此方法会在调试模式下触发断言，并在发布模式下抛出异常。

调用此方法会在 [context] 中最近的 [DefaultTabController] 上创建一个依赖。

<callout-box>

典型用法如下：

```dart
TabController controller = DefaultTabController.of(context);
```

</callout-box>

另请参阅：

- [DefaultTabController.maybeOf]，与此方法类似，但如果找不到 [DefaultTabController] 祖先则返回空。

## 实例属性

### animationDuration

控制 DefaultTabController 和 TabBarView 动画的持续时间。

默认为 kTabScrollDuration。

### child

树中位于此组件下方的组件。

通常是一个 [Scaffold]，其 [AppBar] 包含一个 [TabBar]。

{@macro flutter.widgets.ProxyWidget.child}

### initialIndex

选中标签的初始索引。

默认为 0。

### length

标签的总数。

通常大于 1。必须与 [TabBar.tabs] 和 [TabBarView.children] 的长度一致。
