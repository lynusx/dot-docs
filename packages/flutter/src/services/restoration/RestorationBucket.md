---
title: RestorationBucket
slug: RestorationBucket-class
---

[RestorationBucket] 保存着应用程序某一部分用于恢复其状态所需的一份份恢复数据。

有关 Flutter 中状态恢复机制的总体概述，参见 [RestorationManager]。

[RestorationBucket] 以一棵树的形式组织，该树以 [RestorationManager.rootBucket] 为根节点，并由 [RestorationManager] 管理。这棵树是可序列化的，必须包含应用程序日后恢复到当前状态所需的全部数据。

[RestorationBucket] 以键值对的形式存储恢复数据。键是一个 [String]，表示在某个 bucket 内唯一标识一份数据的恢复 ID。值可以是任何能通过 [StandardMessageCodec] 序列化的内容。此外，[RestorationBucket] 还可以拥有子 bucket，子 bucket 在其父 bucket 内同样通过唯一的恢复 ID 标识。

在状态恢复期间，先前存储在 [RestorationBucket] 层级结构中的数据会重新提供给应用程序，用于将其恢复到数据被收集时的状态。恢复到之前状态的操作，可能发生在应用启动时（例如应用在后台运行时被正常终止后），也可能发生在应用已经运行了一段时间之后。

## 生命周期

很少直接通过构造函数实例化 [RestorationBucket]。相反，当某个实体想要在恢复 bucket 中存储或获取数据时，通常会通过调用 [claimChild] 从父 bucket 获取一个子 bucket。如果没有可用的父 bucket，可以使用 [RestorationManager.rootBucket] 作为父 bucket。在获取子 bucket 时，获取者必须提供它想要拥有的子 bucket 的恢复 ID。给定恢复 ID 的子 bucket 最多只能有一个所有者。如果另一个所有者尝试从同一个父 bucket 获取具有相同 ID 的 bucket，将会抛出异常（参见 [claimChild] 中的讨论）。给定所有者用于获取子 bucket（以及在该子 bucket 中存储数据，见下文）的恢复 ID，必须在多次应用启动之间保持稳定，以确保应用重启后，所有者能够重新获取到它在上一次运行期间存储的相同数据。

按照惯例，bucket 的所有者对存储在 bucket 中的值拥有独占访问权限。它可以通过 [read]、[write] 和 [remove] 方法读取、添加、修改和删除值。总体而言，所有者应该把恢复其当前状态所需的全部数据存储在该 bucket 中。如果其当前状态发生变化，bucket 中的数据必须相应更新。同时，bucket 中的数据应保持在最小限度。例如，对于可以从其他来源（如数据库或 Web 服务）获取的数据，bucket 中只需存储足以重新获取该数据的信息（例如 ID 或资源定位符）。除了管理 bucket 中的数据外，所有者还可以将该 bucket 提供给其他实体，供它们通过 [claimChild] 从中获取子 bucket，满足自身的恢复需求。

由 [claimChild] 返回的 bucket，可能包含所有者先前（例如在应用程序上一次运行期间）存储在其中的状态信息，也可能是空的。如果 bucket 中包含数据，所有者应该使用之前存储在 bucket 中的信息来恢复其状态。如果 bucket 是空的，它可以将自身初始化为默认值。

当某个 bucket 中存储的数据不再需要用于将应用程序恢复到其当前状态时（例如因为该 bucket 的所有者已不再显示在屏幕上），必须对该 bucket 调用 [dispose]。这会将该 bucket 中存储的所有信息从应用程序的恢复数据中移除，日后应用程序恢复到此状态时，这些信息将不再可用。

## 构造函数

### child

```dart
RestorationBucket.child({
  required String restorationId,
  required RestorationBucket parent,
  required Object? debugOwner,
})
```

创建一个子 bucket，并使用给定的 `parent` 在给定的 [restorationId] 下存储的数据对其进行初始化。

如果 `parent` 在给定 ID 下没有存储任何子数据，则不能使用此构造函数。在这种情况下，应先创建一个空 bucket（通过 [RestorationBucket.empty]），再让父 bucket 通过 [adoptChild] 收养它。

{@macro flutter.services.RestorationBucket.empty.bucketCreation}

### empty

```dart
RestorationBucket.empty({
  required String restorationId,
  required Object? debugOwner,
})
```

创建一个空的 [RestorationBucket]，供 [adoptChild] 使用，以将其添加到 bucket 层级结构中。

{@template flutter.services.RestorationBucket.empty.bucketCreation}
直接实例化 bucket 的情况很少见，大多数 bucket 都是通过 [claimChild] 从父 bucket 获取子 bucket 创建的。如果没有可用的父 bucket，可以使用 [RestorationManager.rootBucket] 作为父 bucket。
{@endtemplate}

### root

```dart
RestorationBucket.root({
  required RestorationManager manager,
  required Map<Object?, Object?>? rawData,
})
```

为给定的恢复 `manager` 创建根 [RestorationBucket]。

`rawData` 必须为 null（在这种情况下会实例化一个空 bucket），或者必须是一个描述整个 bucket 层级结构的嵌套映射，格式如下：

```javascript
{
 'v': {  // key-value pairs
    // * key is a string representation a restoration ID
    // * value is any primitive that can be encoded with [StandardMessageCodec]
   '<restoration-id>: <Object>,
  },
 'c': {  // child buckets
   'restoration-id': <nested map representing a child bucket>
  }
}
```

{@macro flutter.services.RestorationBucket.empty.bucketCreation}

## 实例属性

### debugOwner

无设置器
通过 [claimChild] 获取此 bucket 时提供的 bucket 所有者。

此值用于错误消息中。仅在调试模式下访问此值才有效，否则将返回 null。

### isReplacing

无设置器
当处理此 bucket 的实体应该从 bucket 中的信息恢复其状态（例如通过 [read] 和 [claimChild]），而不是把当前状态信息复制到 bucket 中（例如通过 [write] 和 [adoptChild]）时，返回 true。

在 [RestorationManager] 被指示使用新提供的恢复数据恢复应用程序之后的那一帧，此标志为 true。

### restorationId

无设置器
此 bucket 在其父 bucket 中当前存储所使用的恢复 ID（如果当前没有父 bucket，则表示它希望被存储所使用的 ID）。

此值永远不为 null。

## 实例方法

### adoptChild

```dart
void adoptChild(RestorationBucket child)
```

收养给定的 `child` bucket。

如果 `child` 原本有父 bucket，它将从原父 bucket 中被移除。

`child` 会在此 bucket 中以其 [restorationId] 存储。如果此 bucket 下已经有一个使用相同 ID 的子 bucket，那个已存在 bucket 的所有者必须在当前帧结束前放弃它（例如将其子 bucket 移动到另一个父 bucket，或将其销毁）。否则，调试模式下会触发异常，提示存在非法的重复恢复 ID。

如果给定的 bucket 已经是此 bucket 的子 bucket，则此调用不产生任何效果。

### claimChild

```dart
RestorationBucket claimChild(
  String restorationId, {
  required Object? debugOwner,
})
```

从此 bucket 中获取具有给定 `restorationId` 的子 bucket 的所有权。

如果应用程序正在恢复到之前的状态，此 bucket 将包含先前存储在其中的全部数据。否则，将返回一个空 bucket。

bucket 的获取者应使用 bucket 中存储的数据，将自身恢复到 bucket 中数据所描述的先前状态。如果 bucket 是空的，应将自身初始化为默认值。每当获取者恢复其状态所需的信息发生变化时，都应更新 bucket 中的数据以反映这一变化。

给定 `restorationId` 的子 bucket 只能有一个所有者。如果另一个所有者获取了具有相同 `restorationId` 的子 bucket，除非之前的所有者已经通过调用 [dispose] 删除了其 bucket，或通过 [adoptChild] 将其移动到新的父 bucket，否则会在当前帧结束时抛出异常。

当不再需要返回的 bucket 时，必须对其调用 [dispose]，以从应用程序的恢复数据中删除存储在其中的信息。

### contains

```dart
bool contains(String restorationId)
```

检查是否有值以给定的 `restorationId` 存储在此 bucket 中。

另请参阅：

- [read]，从 bucket 中获取存储的值。
- [write]，向 bucket 中存储一个值。
- [remove]，从 bucket 中移除一个值。

### dispose

```dart
void dispose()
```

从 bucket 层级结构中删除该 bucket 以及其中存储的全部数据。

调用 [dispose] 后，存储在此 bucket 及其子 bucket 中的数据将不再是应用程序恢复数据的一部分。日后应用程序恢复到此状态时，原本存储在此 bucket 中的数据将不再可用。子 bucket 的所有者需要自行决定，是将其（通过 [adoptChild]）移动到仍属于 bucket 层级结构的新父 bucket，还是同样对其调用 [dispose]。

此方法只能由该对象的所有者调用。

### finalize

```dart
void finalize()
```

由 [RestorationManager] 在此 bucket 的数据被序列化并发送到引擎之前调用。

暴露此方法是为了便于对 [RestorationBucket] 进行独立测试。

### read

```dart
P? read(String restorationId)
```

返回当前以给定 `restorationId` 存储在此 bucket 中的、类型为 `P` 的值。

如果该 ID 下没有存储任何内容，则返回 null。如果该 ID 下存储的值不是 `P` 类型，则会抛出异常。

另请参阅：

- [write]，向 bucket 中存储一个值。
- [remove]，从 bucket 中移除一个值。
- [contains]，检查给定的恢复 ID 下是否存储了任何值。

### remove

```dart
P? remove(String restorationId)
```

从此 bucket 中删除当前以给定 `restorationId` 存储的值。

从 bucket 中移除的值会被转换为 `P` 类型并返回。如果该 ID 下没有存储任何值，则返回 null。

另请参阅：

- [read]，从 bucket 中获取存储的值。
- [write]，向 bucket 中存储一个值。
- [contains]，检查给定的恢复 ID 下是否存储了任何值。

### rename

```dart
void rename(String newRestorationId)
```

将此 bucket 在其父 bucket 中已存储（或即将存储）所使用的恢复 ID 更改为 `newRestorationId`。

如果此 bucket 已经以给定的 ID 存储，则此调用不产生任何效果。

如果另一个所有者已经获取了具有给定 `newId` 的 bucket，除非该所有者已经通过调用 [dispose] 删除了其 bucket、通过 [rename] 将其重命名为另一个 ID，或通过 [adoptChild] 将其移动到新的父 bucket，否则会在当前帧结束时抛出异常。

### write

```dart
void write(String restorationId, P value)
```

在此 bucket 中，以给定的 `restorationId` 存储给定的、类型为 `P` 的 `value`。

先前以该 ID 存储的任何值都会被新值覆盖。给定的 `value` 必须能通过 [StandardMessageCodec] 序列化。

null 值会被原样存储到 bucket 中。要移除一个值，使用 [remove]。

另请参阅：

- [read]，从 bucket 中获取存储的值。
- [remove]，从 bucket 中移除一个值。
- [contains]，检查给定的恢复 ID 下是否存储了任何值。
