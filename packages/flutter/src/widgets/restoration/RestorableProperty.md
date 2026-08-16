---
title: RestorableProperty
slug: RestorableProperty-class
---

管理一个类型为 `T` 的对象，[State] 对象希望在状态恢复期间恢复该对象的值。

该属性包装了一个类型为 `T` 的对象。它知道如何将其值存储到恢复数据中，也知道如何根据先前存储在恢复数据中的信息重新实例化该对象。

如何将被包装的对象存储到恢复数据中，这部分知识被编码在 [toPrimitives] 方法中；如何根据这些数据重新实例化该对象，这部分知识被编码在 [fromPrimitives] 方法中。调用 [toPrimitives] 必须返回一个可以用 [StandardMessageCodec] 序列化的、表示被包装对象的表示形式。如果返回了任何集合（例如 [List]、[Map] 等），在这些集合从 [toPrimitives] 返回之后就不得再被修改。在之后的某个时间点（可能是应用重启之后），从 [toPrimitives] 获取的数据可能会被交回给属性的 [fromPrimitives] 方法，以将其恢复到该数据所描述的先前状态。

[RestorableProperty] 需要使用一个在所属 mixin 内唯一的恢复 ID 注册到 [RestorationMixin]。[RestorationMixin] 提供并管理 [RestorationBucket]，[toPrimitives] 返回的数据就存储在其中。

每当 [toPrimitives] 返回的值（或 [enabled] getter）发生变化时，[RestorableProperty] 必须调用 [notifyListeners]。这会触发 [RestorationMixin] 将其在 [RestorationBucket] 中为该属性存储的数据更新为 [toPrimitives] 返回的最新信息。

当该属性注册到 [RestorationMixin] 时，该 mixin 会检查是否存在该属性可用的恢复数据。如果存在，mixin 会对该属性调用 [fromPrimitives]，该调用必须返回一个与提供该恢复数据时属性所包装的对象（即当时通过 [toPrimitives] 获取该数据时的对象）相匹配的对象。如果没有可用于恢复该属性所包装对象的恢复数据，mixin 会调用 [createDefaultValue]。这两个方法中任一方法返回的值随后都会传给该属性的 [initWithValue] 方法。

通常，[RestorableProperty] 的子类会保留 [initWithValue] 传给它们的值，并使其可供拥有该属性的 [State] 对象访问。不过，[RestorableProperty] 这个基类本身并不规定应当如何处理传给 [initWithValue] 的值。

在一个 [RestorableProperty] 的生命周期中，[RestorationMixin] 可能会多次调用 [fromPrimitives]/[createDefaultValue]，随后再调用 [initWithValue]：每当有新的恢复数据提供给该属性所注册的 [RestorationMixin] 时，就会重复这样的循环——调用 [fromPrimitives]（如果新的恢复数据中包含可用于恢复该属性的信息）或调用 [createDefaultValue]（如果新的恢复数据中没有该属性的相关信息），随后再调用 [initWithValue]。每当调用 [initWithValue] 时，该属性都应当忘记它之前包装的旧值，并使用新提供的值重新初始化自身。

在典型的使用场景中，[RestorableProperty] 的子类要么在初始化 [State] 对象的成员变量时被实例化，要么在 [State.initState] 中被实例化。随后它会在 [RestorationMixin.restoreState] 中注册到某个 [RestorationMixin]，并最终在 [State.dispose] 中被 [dispose]。在不太常见的使用场景中（例如某个 [RestorableProperty] 中存储的值只在 [State] 对象处于特定状态时才需要），可以在首次调用 [RestorationMixin.restoreState] 之后的任意时刻将 [RestorableProperty] 注册到某个 [RestorationMixin]。也可以在拥有该属性的 [State] 对象被销毁之前，通过调用 [RestorationMixin.unregisterFromRestoration] 将某个 [RestorableProperty] 从 [RestorationMixin] 中取消注册。不过这种做法并不常见，它会从恢复数据中删除该属性贡献的信息（也就是说，该属性的值在未来的状态恢复中将不再被恢复）。

另请参阅：

- [RestorableValue]，一种 [RestorableProperty]，它通过一个 `value` getter 和 setter 使被包装的值可供所属的 [State] 对象访问。
- [RestorationMixin]，[RestorableProperty] 必须注册到的对象。
- [RestorationManager]，介绍了 Flutter 中状态恢复的工作原理。

## 构造函数

### new

```dart
RestorableProperty()
```

创建一个 [RestorableProperty]。

## 实例属性

### enabled

无 setter
[toPrimitives] 当前返回的对象是否应当被包含在恢复状态中。

当该值返回 false 时，恢复数据中不会包含该属性的任何信息，下一次使用恢复数据进行状态恢复时，该属性会被初始化为其默认值（通过 [createDefaultValue] 获取）。

每当该 getter 返回的值发生变化时，必须调用 [notifyListeners]。当该值从 true 变为 false 时，最近一次从 [toPrimitives] 获取的信息会从恢复数据中移除。当该值从 false 变为 true 时，会调用 [toPrimitives]，将该属性提供的最新恢复信息添加到恢复数据中。

### isRegistered

无 setter
该属性当前是否已注册到某个 [RestorationMixin]。

### state

无 setter
该属性所注册到的 [State] 对象。

只能在 [isRegistered] 为 true 时调用。

## 实例方法

### createDefaultValue

```dart
T createDefaultValue()
```

如果没有可用于恢复该属性值的恢复数据，[RestorationMixin] 会调用此方法以获取该属性的默认值。

该方法返回在没有可用恢复数据时该属性应当包装的默认值。调用此方法之后，会以其返回值作为参数调用 [initWithValue]。

在 [RestorableProperty] 的生命周期中，该方法可能会被多次调用。每当有新的恢复数据提供给该属性所注册的 [RestorationMixin] 时，都会在调用 [initWithValue] 之前先调用此方法或 [fromPrimitives]。

### fromPrimitives

```dart
T fromPrimitives(Object? data)
```

[RestorationMixin] 调用此方法，将先前从 [toPrimitives] 获取的 `data` 转换回该属性应当包装的类型为 `T` 的对象。

该方法返回的对象会被传给 [initWithValue]，以将该属性当前包装的值恢复为提供的 `data` 所描述的值。

在 [RestorableProperty] 的生命周期中，该方法可能会被多次调用。每当有新的恢复数据提供给该属性所注册的 [RestorationMixin] 时，都会在调用 [initWithValue] 之前先调用此方法或 [createDefaultValue]。

### initWithValue

```dart
void initWithValue(T value)
```

[RestorationMixin] 会以 [createDefaultValue] 或 [fromPrimitives] 返回的 `value` 作为参数调用此方法，以设置该属性当前所包装的值。

在 [RestorableProperty] 的生命周期中，每当有新的恢复数据提供给该属性所注册的 [RestorationMixin] 时，[initWithValue] 方法都可能会被多次调用。调用 [initWithValue] 时，该属性应当忘记其先前的值，并使用新提供的 `value` 重新初始化自身。

### toPrimitives

```dart
Object? toPrimitives()
```

[RestorationMixin] 调用此方法，以获取该属性希望存储到恢复数据中的信息。

返回的对象必须能够用 [StandardMessageCodec] 序列化，如果其中包含任何集合，这些集合在从此方法返回之后不应再被修改。

此方法返回的信息，可能会在之后的某个时间点（可能是应用重启之后）通过调用 [fromPrimitives] 交回给该属性，以恢复该属性当前所包装的值。

当此方法返回的值发生变化时，该属性必须调用 [notifyListeners]。每当该属性的监听器收到通知时，[RestorationMixin] 都会调用此方法。
