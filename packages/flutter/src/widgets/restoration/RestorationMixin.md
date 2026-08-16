---
title: RestorationMixin
slug: RestorationMixin-mixin
---

管理某个 [StatefulWidget] 的 [State] 对象的恢复数据。

恢复数据可以被序列化输出，并在之后的某个时间点用于将 [State] 对象中的有状态成员恢复为生成该数据时的相同值。

该 mixin 会将 [State] 对象的恢复数据组织在 [RestorableProperty] 中。[State] 对象希望在状态恢复期间恢复的所有信息，都需要保存在 [RestorableProperty] 的子类中。例如，要恢复某个计数器应用中的计数值，该值应当存储在一个类型为 [RestorableInt] 的成员变量中，而不是一个类型为 [int] 的普通成员变量中。

该 mixin 确保 [RestorableProperty] 的当前值会作为恢复状态的一部分被序列化。至于属性中存储的数据是否始终保持最新，则由 [State] 自行负责。当组件根据先前生成的恢复数据进行恢复时，[RestorableProperty] 的值会自动恢复为恢复数据被序列化输出时的值。

在使用该 mixin 的 [State] 中，[RestorableProperty] 通常在初始化成员变量时被实例化。该 mixin 的使用者必须重写 [restoreState]，并在此方法中通过调用 [registerForRestoration] 注册之前实例化的 [RestorableProperty]。该 mixin 会在 [State.initState] 之后立即首次调用此方法。注册完成后，属性中存储的值要么已恢复为其先前的值，要么——如果没有可用于恢复的恢复数据——会被初始化为该属性特定的默认值。在 [State] 对象生命周期结束时，所有可恢复属性都必须在 [State.dispose] 中被销毁。

除了在 [State.initState] 之后立即被调用之外，每当有新的恢复数据提供给该 mixin 时，[restoreState] 也会再次被调用。这种情况发生时，[State] 对象必须再次通过 [registerForRestoration] 重新注册所有属性，以将它们恢复为新恢复数据所描述的先前值。所有依赖某个可恢复属性当前值的初始化逻辑都应当放在 [restoreState] 方法中，以确保在 [State] 对象生命周期内属性被恢复为不同值时，这些逻辑能够重新执行。

在内部，该 mixin 会使用 [State] 提供的 [restorationId]，从外层 [RestorationScope] 获取一个 [RestorationBucket]，并将所有已注册属性的恢复数据存储在其中。该 [restorationId] 在外层 [RestorationScope] 中必须唯一。如果 [restorationId] 为 null，或者不存在外层 [RestorationScope]，则使用该 mixin 的 [State] 对象的状态恢复功能会被禁用。在这种情况下，已注册属性的值在状态恢复期间将不会被恢复。

用于存储已注册属性的 [RestorationBucket] 可通过 [bucket] getter 获取。直接操作该 bucket 并不常见，不过 [State] 对象可以将该 bucket 提供给其后代，供它们获取子 bucket。为此，会借助 [UnmanagedRestorationScope]，在 [State.build] 中将 [bucket] 注入组件树。

如果状态恢复功能已关闭，[bucket] getter 会返回 null。如果在组件生命周期内状态恢复功能被开启或关闭（例如因为 [restorationId] 从 null 变为非 null），该 getter 返回的值也会相应地在 null 和非 null 之间切换。此时该 mixin 会自行调用 [didToggleBucket]，以将这一变化通知给 [State] 对象。只要 [State] 对象不直接操作 [bucket]，就无需重写此方法。

每当 [restorationId] 返回的值发生变化时，都必须调用 [didUpdateRestorationId]（除非该变化已经触发了对 [didUpdateWidget] 的调用）。

{@tool dartpad}
本示例演示了如何使用 [RestorationMixin] 和 [RestorableInt] 让一个简单的计数器应用支持状态恢复。

** See code in examples/api/lib/widgets/restoration/restoration_mixin.0.dart **
{@end-tool}

另请参阅：

- [RestorableProperty]，该 mixin 所管理的所有恢复属性的基类。
- [RestorationManager]，介绍了 Flutter 中状态恢复的工作原理。
- [RestorationScope]，在组件树中为恢复 ID 创建一个新的命名空间。

## 实例属性

### bucket

无 setter
用于存储注册到该 mixin 的 [RestorableProperty] 的恢复数据的 [RestorationBucket]。

该 bucket 是使用 [restorationId] 从外层 [RestorationScope] 获取的。

如果状态恢复功能已关闭，该 getter 会返回 null。当该 mixin 在其生命周期内开启或关闭状态恢复功能时（因此该 getter 的返回值在 null 与非 null 之间切换时），会调用 [didToggleBucket]。

直接操作该 bucket 并不常见。不过，可以借助 [UnmanagedRestorationScope]，在 [State] 的 `build` 方法中将该 bucket 注入组件树，从而允许后代从该 bucket 获取子 bucket，以满足自身的恢复需求。

### restorationId

无 setter
用于存储该 mixin 中所有已注册属性恢复数据的 [RestorationBucket] 所使用的恢复 ID。

该恢复 ID 用于从外层 [RestorationScope]（通过 [RestorationScope.of] 访问）获取一个子 [RestorationScope]，且该 ID 在该作用域内必须唯一（否则在调试模式下会触发异常）。

如果该 getter 返回 null，或者不存在可用的外层 [RestorationScope]，则该 mixin 的状态恢复功能会被关闭。当状态恢复功能关闭时，已注册属性的值将无法被恢复。

每当该 getter 返回的值发生变化时，都必须调用 [didUpdateRestorationId]（除非该变化已经触发了对 [didUpdateWidget] 的调用）。

该 getter 返回的恢复 ID 通常是在该 [State] 对象所关联的 [StatefulWidget] 的构造函数中提供的。

### restorePending

无 setter
是否会在下一次构建阶段开始时调用 [restoreState]。

当有新的恢复数据提供给该 mixin，但已注册的 [RestorableProperty] 尚未恢复为新恢复数据所描述的新值时，返回 true。当下一次构建周期开始时调用 [restoreState] 后，这些属性就会恢复相应的值。

在此值为 true 期间，[bucket] 仍会返回带有旧恢复数据的旧 bucket。它会在 [restoreState] 被调用之前更新为带有新数据的新 bucket。

## 实例方法

### didToggleBucket

```dart
void didToggleBucket(RestorationBucket? oldBucket)
```

当 [bucket] 在 null 与非 null 值之间切换时调用。

希望直接操作该 bucket 的 [State] 对象可以重写此方法，以便在有新 bucket 可用时向其中存储额外的值，或者在该 bucket 消失时将存储在其中的值保存到别处。这种做法并不常见，应当优先考虑将这些值存储在 [RestorableProperty] 中。

当 [bucket] getter 从非 null 变为 null 时，会向此方法提供 `oldBucket`。当 [bucket] 从 null 变为非 null 时，`oldBucket` 参数为 null。

另请参阅：

- [restoreState]，当 [bucket] 从一个非 null 值变为另一个非 null 值时会调用它。

### didUpdateRestorationId

```dart
void didUpdateRestorationId()
```

当 [restorationId] 返回的值发生变化时，必须调用此方法。

该方法会由 [didUpdateWidget] 自动调用。因此，如果 [restorationId] 的变化是由组件更新引起的，则可以省略对此方法的手动调用。

### registerForRestoration

```dart
void registerForRestoration(
  RestorableProperty<Object?> property,
  String restorationId,
)
```

为状态恢复注册一个 [RestorableProperty]。

此注册操作会将提供的 `property` 与提供的 `restorationId` 关联起来。如果存在该 `restorationId` 对应的恢复数据，该属性的值会恢复为恢复数据所描述的值。如果没有可用的恢复数据，该属性会被初始化为该属性特定的默认值。

[State] 对象中的每个属性都必须以唯一的 ID 注册。只有已注册的属性才会在状态恢复期间恢复其值。

通常，此方法会在 [restoreState] 内部被调用，以注册所属 [State] 对象的所有可恢复属性。不过，如果某个 [RestorableProperty] 只在 [State] 内满足特定条件时才需要，也可以在首次调用 [restoreState] 之后的任意时刻调用 [registerForRestoration]。

在 [restoreState] 之外注册的属性，除非已通过 [unregisterFromRestoration] 取消注册，否则必须在下一次调用 [restoreState] 时在该方法内重新注册。

### restoreState

```dart
void restoreState(RestorationBucket? oldBucket, bool initialRestore)
```

用于初始化或恢复 [State] 对象所使用的 [RestorableProperty]。

即使状态恢复功能已关闭，或该 [State] 对象没有可用的恢复数据，此方法也总会在 [State.initState] 之后立即被调用至少一次，以便将 [RestorableProperty] 注册到该 mixin 中。

通常，会在此方法内调用 [registerForRestoration]，将 [State] 对象所使用的所有 [RestorableProperty] 注册到该 mixin 中。此注册操作要么会将该属性的值恢复为恢复数据所描述的值（如果有可用数据的话），要么——如果没有可用的恢复数据——会将其初始化为该属性特定的默认值。

每当有新的恢复数据（以新 [bucket] 的形式）提供给该 mixin 时，此方法都会再次被调用。这种情况发生时，[State] 对象必须重新注册之前注册过的所有属性，这会将它们的值恢复为新恢复数据所描述的值。

由于当提供新的恢复状态时，此方法可能会更改已注册属性的值，因此所有依赖某个 [RestorableProperty] 特定值的初始化逻辑都应当包含在此方法中。这样，当 [RestorableProperty] 根据新提供的恢复数据恢复其值时，这些逻辑就能重新执行。

此方法首次被调用时，提供的 `oldBucket` 参数始终为 null。在之后由新恢复数据（以新 bucket 的形式）触发的调用中，提供的参数是 [bucket] 的前一个值。

### unregisterFromRestoration

```dart
void unregisterFromRestoration(RestorableProperty<Object?> property)
```

将某个 [RestorableProperty] 从状态恢复中取消注册。

`property` 的值会从恢复数据中移除，如果该数据在未来的状态恢复中被使用，该属性将不会被恢复。

调用此方法并不常见，但如果某个 [RestorableProperty] 的数据只在 [State] 对象处于特定状态时才有意义，则可能有必要这样做。当某个属性的数据不再需要用于恢复 [State] 对象的内部状态时，可以通过调用此方法将其从恢复数据中移除。
