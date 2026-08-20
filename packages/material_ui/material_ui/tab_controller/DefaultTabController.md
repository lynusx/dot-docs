---
title: DefaultTabController
slug: DefaultTabController-class
---

The [TabController] for descendant widgets that don't specify one explicitly.

Learn more about [DefaultTabController] on the [Flutter YouTube channel](https://www.youtube.com/watch?v=POtoEH-5l40).

[DefaultTabController] is an inherited widget that is used to share a [TabController] with a [TabBar] or a [TabBarView]. It's used when sharing an explicitly created [TabController] isn't convenient because the tab bar widgets are created by a stateless parent widget or by different parent widgets.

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

Creates a default tab controller for the given [child] widget.

The [length] argument is typically greater than one. The [length] must match [TabBar.tabs]'s and [TabBarView.children]'s length.

## 静态方法

### maybeOf

```dart
TabController? maybeOf(BuildContext context)
```

The closest instance of [DefaultTabController] that encloses the given context, or null if none is found.

<callout-box>

Typical usage is as follows:

```dart
TabController? controller = DefaultTabController.maybeOf(context);
```

</callout-box>

Calling this method will create a dependency on the closest [DefaultTabController] in the [context], if there is one.

See also:

- [DefaultTabController.of], which is similar to this method, but asserts if no [DefaultTabController] ancestor is found.

### of

```dart
TabController of(BuildContext context)
```

The closest instance of [DefaultTabController] that encloses the given context.

If no instance is found, this method will assert in debug mode and throw an exception in release mode.

Calling this method will create a dependency on the closest [DefaultTabController] in the [context].

<callout-box>

Typical usage is as follows:

```dart
TabController controller = DefaultTabController.of(context);
```

</callout-box>

See also:

- [DefaultTabController.maybeOf], which is similar to this method, but returns null if no [DefaultTabController] ancestor is found.

## 实例属性

### animationDuration

Controls the duration of DefaultTabController and TabBarView animations.

Defaults to kTabScrollDuration.

### child

The widget below this widget in the tree.

Typically a [Scaffold] whose [AppBar] includes a [TabBar].

{@macro flutter.widgets.ProxyWidget.child}

### initialIndex

The initial index of the selected tab.

Defaults to zero.

### length

The total number of tabs.

Typically greater than one. Must match [TabBar.tabs]'s and [TabBarView.children]'s length.
