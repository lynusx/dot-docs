---
title: RootElementMixin
slug: RootElementMixin-mixin
---

供树的根节点元素使用的 Mixin。

只有根元素才能显式设置其 owner。所有其他元素都从其父级继承 owner。

## 实例方法

### assignOwner

```dart
void assignOwner(BuildOwner owner)
```

设置该元素的 owner。该 owner 会传播给此元素的所有子孙元素。

owner 负责管理脏元素列表。

[WidgetsBinding] 引入了主 owner，即 [WidgetsBinding.buildOwner]，并在调用 [runApp] 时将其赋给组件树。绑定负责通过调用 build owner 的 [BuildOwner.buildScope] 方法来驱动构建流水线。参见 [WidgetsBinding.drawFrame]。
