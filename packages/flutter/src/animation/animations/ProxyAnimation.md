---
title: ProxyAnimation
slug: ProxyAnimation-class
---

作为另一个动画代理的动画。

代理动画之所以有用，是因为其父动画是可变的。例如，一个对象可以创建一个代理动画，将该代理交给另一个对象，然后再改变该代理从中获取值的动画。

## 构造函数

### new

```dart
ProxyAnimation([Animation<double>? animation])
```

创建一个代理动画。

如果省略 animation 参数，该代理动画的状态将为 [AnimationStatus.dismissed]，值为 0.0。

## 实例属性

### parent

无设置器
此动画将代理其值的动画。

此值是可变的。改变时，代理动画上的监听器会自动更新为监听新的父动画。
