---
title: ListWheelChildDelegate
slug: ListWheelChildDelegate-class
---

A delegate that supplies children for [ListWheelScrollView].

[ListWheelScrollView] lazily constructs its children during layout to avoid creating more children than are visible through the [Viewport]. This delegate is responsible for providing children to [ListWheelScrollView] during that stage.

See also:

- [ListWheelChildListDelegate], a delegate that supplies children using an explicit list.
- [ListWheelChildLoopingListDelegate], a delegate that supplies infinite children by looping an explicit list.
- [ListWheelChildBuilderDelegate], a delegate that supplies children using a builder callback.

## 实例属性

### estimatedChildCount
no setter
Returns an estimate of the number of children this delegate will build.

## 实例方法

### build

```dart
Widget? build(BuildContext context, int index)
```

Return the child at the given index. If the child at the given index does not exist, return null.

### shouldRebuild

```dart
bool shouldRebuild(covariant ListWheelChildDelegate oldDelegate)
```

Called to check whether this and the old delegate are actually 'different', so that the caller can decide to rebuild or not.

### trueIndexOf

```dart
int trueIndexOf(int index)
```

Returns the true index for a child built at a given index. Defaults to the given index, however if the delegate is [ListWheelChildLoopingListDelegate], this value is the index of the true element that the delegate is looping to.


Example: [ListWheelChildLoopingListDelegate] is built by looping a list of length 8. Then, trueIndexOf(10) = 2 and trueIndexOf(-5) = 3.

