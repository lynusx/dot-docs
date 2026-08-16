---
title: DeviceOrientationBuilder
slug: DeviceOrientationBuilder-class
---

构建一个可以依赖设备方向的组件树。

方向信息来自 [MediaQuery.orientationOf]，它反映的是平台报告的实际设备方向。这确保了该方向与 [MediaQueryData.orientation] 保持一致，并能在可折叠设备等设备方向可能与布局尺寸不一致的场景中表现正确。

这与 [OrientationBuilder] 不同，后者是根据父组件的布局约束（宽度与高度的比较）来判断方向，而非依据设备的物理方向。

{@tool snippet}
该示例展示了如何使用 [DeviceOrientationBuilder] 根据设备方向显示不同的组件。

```dart
DeviceOrientationBuilder(
  builder: (BuildContext context, Orientation orientation) {
    return Text(orientation == Orientation.portrait
        ? 'Device is in Portrait'
        : 'Device is in Landscape');
  },
)
```

{@end-tool}

该组件需要一个 [MediaQuery] 祖先节点才能获取方向信息，通常由 [MaterialApp] 或 [WidgetsApp] 提供。

另请参阅：

- [OrientationBuilder]：根据父组件的布局约束而非设备方向进行构建。
- [MediaQueryData.orientation]：直接从 [MediaQuery] 提供设备方向。
- [LayoutBuilder]：公开完整的布局约束。

## 构造函数

### new

```dart
const DeviceOrientationBuilder({
  Key? key,
  required OrientationWidgetBuilder builder,
})
```

创建一个设备方向构建器。

## 实例属性

### builder

根据设备方向构建位于该组件下方的组件。

方向信息来自 [MediaQuery.orientationOf]，它反映的是平台报告的实际设备方向。
