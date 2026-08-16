---
title: UniqueWidget
slug: UniqueWidget-class
---

在组件树中始终只存在一个膨胀（inflated）实例的有状态组件的基类。

此类组件必须指定一个 [GlobalKey]。子类可以根据自身的 [Type] 对象生成这个 key，例如通过调用 `super(key: new GlobalObjectKey(MyWidget))`，其中 `MyWidget` 是子类的名称。

由于同一时间只能有一个实例被膨胀，所以对应的 [State] 对象也始终只有一个。为方便起见，该对象通过 [currentState] 属性对外暴露。

在继承 [UniqueWidget] 时，需要将对应的 [State] 子类作为类型参数提供。

## 构造函数

### new

```dart
const UniqueWidget({required Key? key})
```

创建一个在组件树中始终只有一个膨胀实例的组件。

[key] 参数是必需的，因为它用于标识此组件唯一的膨胀实例。

## 实例属性

### currentState

无 setter
此组件唯一膨胀实例所对应的 state。

如果该组件当前不在组件树中，则可能为 null。
