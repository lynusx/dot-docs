---
title: RadioGroupRegistry
slug: RadioGroupRegistry-class
---

用于注册一组 radio 的抽象接口。

使用 [registerClient] 或 [unregisterClient] 处理 radio 的注册。

registry 负责管理这些 radio 的分组值。radio 需要调用 [onChanged] 来通知分组值需要变更。

## 实例属性

### groupValue

无 setter
该分组的分组值。

### onChanged

无 setter
通知 registry 某个 radio 被选中或取消选中。

## 实例方法

### registerClient

```dart
void registerClient(RadioClient<T> radio)
```

注册一个 radio 客户端。

子类可为已注册的客户端提供额外功能，例如键盘导航。

### unregisterClient

```dart
void unregisterClient(RadioClient<T> radio)
```

注销一个 radio 客户端。
