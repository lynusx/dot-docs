---
title: MaterialStateMixin
slug: MaterialStateMixin-mixin
---

用于 [State] 类的 mixin,适用于需要感知其子组件 [WidgetState] 值变化的场景。

单纯将此 mixin 应用于 [State] 类不会产生任何效果,但在编写包含子级 [InkWell]、[GestureDetector]、[MouseRegion] 或 [Focus] 组件的 `build` 方法时会很有帮助。这类 [State] 类无需为每种用户交互手动创建处理程序,而是可以提供一个 `ValueChanged<bool>` 函数,让 [MaterialStateMixin] 管理当前生效的 [WidgetState] 集合,并在需要时调用 [setState]。

<callout-box>

此示例展示了如何编写一个使用 [MaterialStateMixin] 类来监听 [WidgetState] 值变化的 [StatefulWidget]。

```dart
class MyWidget extends StatefulWidget {
  const MyWidget({super.key, required this.color, required this.child});

  final WidgetStateColor color;
  final Widget child;

  @override
  State<MyWidget> createState() => MyWidgetState();
}

class MyWidgetState extends State<MyWidget> with MaterialStateMixin<MyWidget> {
  @override
  Widget build(BuildContext context) {
    return InkWell(
      onFocusChange: updateMaterialState(WidgetState.focused),
      child: ColoredBox(
        color: widget.color.resolve(materialStates),
        child: widget.child,
      ),
    );
  }
}
```

</callout-box>

## 实例属性

### isDisabled

无 setter
用于获取此类是否将 [WidgetState.disabled] 视为生效状态的 getter。

### isDragged

无 setter
用于获取此类是否将 [WidgetState.dragged] 视为生效状态的 getter。

### isErrored

无 setter
用于获取此类是否将 [WidgetState.error] 视为生效状态的 getter。

### isFocused

无 setter
用于获取此类是否将 [WidgetState.focused] 视为生效状态的 getter。

### isHovered

无 setter
用于获取此类是否将 [WidgetState.hovered] 视为生效状态的 getter。

### isPressed

无 setter
用于获取此类是否将 [WidgetState.pressed] 视为生效状态的 getter。

### isScrolledUnder

无 setter
用于获取此类是否将 [WidgetState.scrolledUnder] 视为生效状态的 getter。

### isSelected

无 setter
用于获取此类是否将 [WidgetState.selected] 视为生效状态的 getter。

### materialStates

管理生效中的 [WidgetState] 值集合;设计用于传给 [WidgetStateProperty.resolve] 方法。

要修改该集合并自动为你调用 [setState],请使用 [setMaterialState]、[addMaterialState] 或 [removeMaterialState]。也可以直接修改该集合,如果你需要在不调用 [setState](从而不触发重新渲染)的情况下修改其内容,这种方式可能是必要的。

要检查单一条件,可使用为每个 [WidgetState] 值提供的便捷 getter,如 [isPressed]、[isHovered]、[isFocused] 等。

## 实例方法

### addMaterialState

```dart
void addMaterialState(WidgetState state)
```

将某个 [WidgetState] 值标记为生效状态的修改器。

### removeMaterialState

```dart
void removeMaterialState(WidgetState state)
```

将某个 [WidgetState] 值标记为未生效状态的修改器。

### setMaterialState

```dart
void setMaterialState(WidgetState state, bool isSet)
```

将某个 [WidgetState] 值标记为生效或未生效状态的修改器。

### updateMaterialState

```dart
ValueChanged<bool> updateMaterialState(
  WidgetState key, {
  ValueChanged<bool>? onChanged,
})
```

回调工厂,接受一个 [WidgetState] 值,并返回一个用于修改 [materialStates] 并调用 [setState] 的闭包。

接受一个可选的第二个具名参数 `onChanged`,可用于通过 [MaterialStateMixin] 接入任意自定义功能。如果提供了该参数,只有当子组件报告的事件导致当前 [WidgetState] 集合发生变化时,才会调用 [onChanged] 函数。

<callout-box>

此示例展示了如何在其他组件中使用 [updateMaterialState] 回调工厂,包括可选的 [onChanged] 回调。

```dart
class MyWidget extends StatefulWidget {
  const MyWidget({super.key, this.onPressed});

  /// 此组件被按下时必须执行的一些重要操作。
  final VoidCallback? onPressed;

  @override
  State<MyWidget> createState() => MyWidgetState();
}

class MyWidgetState extends State<MyWidget> with MaterialStateMixin<MyWidget> {
  @override
  Widget build(BuildContext context) {
    return ColoredBox(
      color: isPressed ? Colors.black : Colors.white,
      child: InkWell(
        onHighlightChanged: updateMaterialState(
          WidgetState.pressed,
          onChanged: (bool val) {
            if (val) {
              widget.onPressed?.call();
            }
          },
        ),
      ),
    );
  }
}
```

</callout-box>
