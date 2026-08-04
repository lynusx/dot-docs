---
title: HeroControllerScope
slug: HeroControllerScope-class
---

An inherited widget to host a hero controller.

The hosted hero controller will be picked up by the navigator in the [child] subtree. Once a navigator picks up this controller, the navigator will bar any navigator below its subtree from receiving this controller.

The hero controller inside the [HeroControllerScope] can only subscribe to one navigator at a time. An assertion will be thrown if the hero controller subscribes to more than one navigators. This can happen when there are multiple navigators under the same [HeroControllerScope] in parallel.

## 构造函数

### new

```dart
const HeroControllerScope({
  Key? key,
  required HeroController? controller,
  required Widget child,
})
```

Creates a widget to host the input [controller].

### none

```dart
const HeroControllerScope.none({Key? key, required Widget child})
```

Creates a widget to prevent the subtree from receiving the hero controller above.

## 静态方法

### maybeOf

```dart
HeroController? maybeOf(BuildContext context)
```

Retrieves the [HeroController] from the closest [HeroControllerScope] ancestor, or null if none exists.

Calling this method will create a dependency on the closest [HeroControllerScope] in the [context], if there is one.

See also:

- [HeroControllerScope.of], which is similar to this method, but asserts if no [HeroControllerScope] ancestor is found.

### of

```dart
HeroController of(BuildContext context)
```

Retrieves the [HeroController] from the closest [HeroControllerScope] ancestor.

If no ancestor is found, this method will assert in debug mode, and throw an exception in release mode.

Calling this method will create a dependency on the closest [HeroControllerScope] in the [context].

See also:

- [HeroControllerScope.maybeOf], which is similar to this method, but returns null if no [HeroControllerScope] ancestor is found.

## 实例属性

### controller
The hero controller that is hosted inside this widget.

