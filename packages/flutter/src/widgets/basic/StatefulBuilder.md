---
title: StatefulBuilder
slug: StatefulBuilder-class
---

一个纯粹（platonic）意义上的组件，既持有状态，又通过调用一个闭包来获取其子组件。

{@youtube 560 315 https://www.youtube.com/watch?v=syvT63CosNE}

传给 [builder] 的 [StateSetter] 函数用于触发重建，而不是使用常规 [State] 的 [State.setState]。

由于调用 [StateSetter] 时会重新调用 [builder]，因此任何代表状态的变量都应保存在 [builder] 函数之外。

{@tool snippet}

这个示例展示了如何使用一个内联的 StatefulBuilder，它既会重建，也持有状态。

```dart
await showDialog<void>(
  context: context,
  builder: (BuildContext context) {
    int? selectedRadio = 0;
    return AlertDialog(
      content: StatefulBuilder(
        builder: (BuildContext context, StateSetter setState) {
          return RadioGroup<int>(
            groupValue: selectedRadio,
            onChanged: (int? value) {
              setState(() => selectedRadio = value);
            },
            child: Column(
              mainAxisSize: MainAxisSize.min,
              children: List<Widget>.generate(4, (int index) {
                return Radio<int>(value: index);
              }),
            ),
          );
        },
      ),
    );
  },
);
```

{@end-tool}

另请参阅：

- [Builder]，纯粹意义上的无状态组件。

## 构造函数

### new

```dart
const StatefulBuilder({Key? key, required StatefulWidgetBuilder builder})
```

创建一个既持有状态、又将 build 委托给回调函数的组件。

## 实例属性

### builder

调用此函数以获取子组件。

每当该组件被包含在其父组件的 build 过程中，且它所同步的旧组件（如果有）具有不同的对象标识时，就会调用该函数。通常，父组件的 build 方法会构造一棵新的组件树，因此新的 Builder 子组件不会与对应的旧组件[完全相同（identical）]。
