---
title: StatefulBuilder
slug: StatefulBuilder-class
---

A platonic widget that both has state and calls a closure to obtain its child widget.

{@youtube 560 315 https://www.youtube.com/watch?v=syvT63CosNE}

The [StateSetter] function passed to the [builder] is used to invoke a rebuild instead of a typical [State]'s [State.setState].

Since the [builder] is re-invoked when the [StateSetter] is called, any variables that represents state should be kept outside the [builder] function.

{@tool snippet}

This example shows using an inline StatefulBuilder that rebuilds and that also has state.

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

See also:

- [Builder], the platonic stateless widget.

## 构造函数

### new

```dart
const StatefulBuilder({Key? key, required StatefulWidgetBuilder builder})
```

Creates a widget that both has state and delegates its build to a callback.

## 实例属性

### builder
Called to obtain the child widget.

This function is called whenever this widget is included in its parent's build and the old widget (if any) that it synchronizes with has a distinct object identity. Typically the parent's build method will construct a new tree of widgets and so a new Builder child will not be [identical] to the corresponding old one.

