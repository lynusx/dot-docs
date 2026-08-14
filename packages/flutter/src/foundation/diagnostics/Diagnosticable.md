---
title: Diagnosticable
slug: Diagnosticable-mixin
---

一个 mixin 类，用于提供字符串和 [DiagnosticsNode] 调试表示形式，描述某个对象的属性。

字符串调试表示是从中间态的 [DiagnosticsNode] 表示生成的。[DiagnosticsNode] 表示还会被显示交互式对象与属性树的调试工具使用。

另请参阅：

- [debugFillProperties]，列出了指定 [DiagnosticsNode] 属性的最佳实践。最常见的用法是重写 [debugFillProperties]，使用现有的 [DiagnosticsProperty] 子类为 [DiagnosticableTreeMixin] 的子类定义自定义属性。
- [DiagnosticableTree]，扩展此类以描述树结构对象的子项。
- [DiagnosticableTree.debugDescribeChildren]，列出了描述 [DiagnosticsNode] 子项的最佳实践。通常基类已经正确描述了节点的子项，或该节点本就没有子项。
- [DiagnosticsProperty]，用于创建没有属性或子项的叶子诊断节点。有许多 [DiagnosticsProperty] 子类可处理常见用例。

## 实例方法

### debugFillProperties

```dart
void debugFillProperties(DiagnosticPropertiesBuilder properties)
```

添加与该节点关联的额外属性。

{@youtube 560 315 https://www.youtube.com/watch?v=DnC7eT-vh1k}

应使用最贴切的现有 [DiagnosticsProperty] 子类来描述每个属性，而不是直接使用 [DiagnosticsProperty] 基类。[DiagnosticsProperty] 子类数量不多，各自覆盖一种常见用例。请考虑哪些值对正在调试大型树的用户是有意义的——调试大型树的用户往往已经被大量信息淹没了。[DiagnosticsNode] 子类中的常见命名参数有助于筛选属性何时显示、如何显示。

`defaultValue`、`showName`、`showSeparator` 和 `level` 能让诊断信息的字符串表示保持简洁，并在属性用处不大时将其隐藏。

- 只要属性的默认值不值得关注，就使用 `defaultValue`。例如，如果某个属性为 null 并不代表出错，就把默认值指定为 null。
- 除非用 `defaultValue` 参数或用 [ObjectFlagProperty] 类将该属性以标志形式条件性显示都无法达到预期效果，否则应避免指定 `level` 参数。
- 只在极少数情况下——不设置 `showName` 和 `showSeparator` 会使字符串输出显得笨拙——才需要指定它们。
  ```dart
  DiagnosticsProperty<Object>('child(3, 4)', null, ifNull: 'is null', showSeparator: false).toString()
  ```

上例展示了如何用 `showSeparator` 得到输出 `child(3, 4) is null`，这比 `child(3, 4): is null` 更整洁。

```dart
DiagnosticsProperty<IconData>('icon', icon, ifNull: '<empty>', showName: false).toString()
```

上例展示了如何用 `showName` 省略属性名——在此上下文中，属性名并没有提供有用的信息。

`ifNull`、`ifEmpty`、`unit` 和 `tooltip` 能让属性描述更清晰。以下代码示例展示了这些参数的良好用法。

## 用于基本类型的 DiagnosticsProperty 子类

- [StringProperty]，支持自动为 [String] 值加上引号。
- [DoubleProperty]，支持为 [double] 值指定度量单位。
- [PercentProperty]，将 [double] 限制在 0 到 1 之间，并格式化为百分比。
- [IntProperty]，支持为 [int] 值指定度量单位。
- [FlagProperty]，将 [bool] 值格式化为一个或多个标志。根据使用场景，有时用 `DiagnosticsProperty<bool>` 表示布尔值比用 [FlagProperty] 更合适——虽然输出更冗长，但含义更明确。

## 其他重要的 [DiagnosticsProperty] 变体

- [EnumProperty]，为枚举值提供简洁的描述，规避了 Dart 枚举类型 `toString` 实现的局限性。
- [IterableProperty]，处理可迭代值，可根据所用的 [DiagnosticsTreeStyle] 自定义显示方式。
- [ObjectFlagProperty]，为属性值是否存在提供简洁的描述。例如，是否指定了 `onClick` 回调，或某个动画是否正在进行。
- [ColorProperty]，属性值为 [Color] 或其子类时必须使用。
- [IconDataProperty]，属性值类型为 [IconData] 时必须使用。

如果以上子类都不适用，可使用 [DiagnosticsProperty] 构造函数，或者在极少数情况下自行创建 [DiagnosticsProperty] 子类，就像处理表示变换的 [Matrix4] 的 [TransformProperty] 那样。一般来说，只要属性值的 `toString` 方法实现良好，直接使用 [DiagnosticsProperty] 即可正常工作。

{@tool snippet}

此示例展示了实现 [debugFillProperties] 的最佳实践，演示了所有常见 [DiagnosticsProperty] 子类及其常见参数的用法。

```dart
class ExampleObject extends ExampleSuperclass {

  // ...various members and properties...

  @override
  void debugFillProperties(DiagnosticPropertiesBuilder properties) {
    // Always add properties from the base class first.
    super.debugFillProperties(properties);

    // Omit the property name 'message' when displaying this String property
    // as it would just add visual noise.
    properties.add(StringProperty('message', message, showName: false));

    properties.add(DoubleProperty('stepWidth', stepWidth));

    // A scale of 1.0 does nothing so should be hidden.
    properties.add(DoubleProperty('scale', scale, defaultValue: 1.0));

    // If the hitTestExtent matches the paintExtent, it is just set to its
    // default value so is not relevant.
    properties.add(DoubleProperty('hitTestExtent', hitTestExtent, defaultValue: paintExtent));

    // maxWidth of double.infinity indicates the width is unconstrained and
    // so maxWidth has no impact.
    properties.add(DoubleProperty('maxWidth', maxWidth, defaultValue: double.infinity));

    // Progress is a value between 0 and 1 or null. Showing it as a
    // percentage makes the meaning clear enough that the name can be
    // hidden.
    properties.add(PercentProperty(
      'progress',
      progress,
      showName: false,
      ifNull: '<indeterminate>',
    ));

    // Most text fields have maxLines set to 1.
    properties.add(IntProperty('maxLines', maxLines, defaultValue: 1));

    // Specify the unit as otherwise it would be unclear that time is in
    // milliseconds.
    properties.add(IntProperty('duration', duration.inMilliseconds, unit: 'ms'));

    // Tooltip is used instead of unit for this case as a unit should be a
    // terse description appropriate to display directly after a number
    // without a space.
    properties.add(DoubleProperty(
      'device pixel ratio',
      devicePixelRatio,
      tooltip: 'physical pixels per logical pixel',
    ));

    // Displaying the depth value would be distracting. Instead only display
    // if the depth value is missing.
    properties.add(ObjectFlagProperty<int>('depth', depth, ifNull: 'no depth'));

    // bool flag that is only shown when the value is true.
    properties.add(FlagProperty('using primary controller', value: primary));

    properties.add(FlagProperty(
      'isCurrent',
      value: isCurrent,
      ifTrue: 'active',
      ifFalse: 'inactive',
    ));

    properties.add(DiagnosticsProperty<bool>('keepAlive', keepAlive));

    // FlagProperty could have also been used in this case.
    // This option results in the text "obscureText: true" instead
    // of "obscureText" which is a bit more verbose but a bit clearer.
    properties.add(DiagnosticsProperty<bool>('obscureText', obscureText, defaultValue: false));

    properties.add(EnumProperty<TextAlign>('textAlign', textAlign, defaultValue: null));
    properties.add(EnumProperty<ImageRepeat>('repeat', repeat, defaultValue: ImageRepeat.noRepeat));

    // Warn users when the widget is missing but do not show the value.
    properties.add(ObjectFlagProperty<Widget>('widget', widget, ifNull: 'no widget'));

    properties.add(IterableProperty<BoxShadow>(
      'boxShadow',
      boxShadow,
      defaultValue: null,
      style: style,
    ));

    // Getting the value of size throws an exception unless hasSize is true.
    properties.add(DiagnosticsProperty<Size>.lazy(
      'size',
      () => size,
      description: '${ hasSize ? size : "MISSING" }',
    ));

    // If the `toString` method for the property value does not provide a
    // good terse description, write a DiagnosticsProperty subclass as in
    // the case of TransformProperty which displays a nice debugging view
    // of a Matrix4 that represents a transform.
    properties.add(TransformProperty('transform', transform));

    // If the value class has a good `toString` method, use
    // DiagnosticsProperty<YourValueType>. Specifying the value type ensures
    // that debugging tools always know the type of the field and so can
    // provide the right UI affordances. For example, in this case even
    // if color is null, a debugging tool still knows the value is a Color
    // and can display relevant color related UI.
    properties.add(DiagnosticsProperty<Color>('color', color));

    // Use a custom description to generate a more terse summary than the
    // `toString` method on the map class.
    properties.add(DiagnosticsProperty<Map<Listenable, VoidCallback>>(
      'handles',
      handles,
      description: handles != null
        ? '${handles!.length} active client${ handles!.length == 1 ? "" : "s" }'
        : null,
      ifNull: 'no notifications ever received',
      showName: false,
    ));
  }
}
```

{@end-tool}

被 [toDiagnosticsNode] 和 [toString] 使用。

不要添加生命周期短于该对象本身的值。

### toDiagnosticsNode

```dart
DiagnosticsNode toDiagnosticsNode({
  String? name,
  DiagnosticsTreeStyle? style,
})
```

返回该对象的调试表示形式，供调试工具和 [DiagnosticsNode.toStringDeep] 使用。

如果此节点与其父节点之间没有有意义的关系描述，则将 [name] 保留为 null。

通常只有在父节点与此节点之间存在非典型关系时，才需要指定 [style] 参数。例如，传入 [DiagnosticsTreeStyle.offstage] 表示某节点处于离屏状态。

### toStringShort

```dart
String toStringShort()
```

该对象的简要描述，通常仅包含 [runtimeType] 和 [hashCode]。

另请参阅：

- [toString]，该对象的详细描述。
