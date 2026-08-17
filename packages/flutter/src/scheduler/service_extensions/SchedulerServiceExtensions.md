---
title: SchedulerServiceExtensions
slug: SchedulerServiceExtensions-enum
---

scheduler 库的服务扩展常量。

框架在注册服务扩展时会用到这些常量，调用这些服务扩展的工具和服务也会用到它们。

要获取每个扩展名对应的 String 值，应通过调用枚举值上的 `.name` 属性来访问。

## 枚举值

### timeDilation

服务扩展的名称，调用它会更改 [timeDilation] 的值，该值决定了为便于开发调试而放慢动画速度的倍数。

另请参阅：

- [timeDilation]，此服务扩展所暴露的字段。
- [SchedulerBinding.initServiceExtensions]，注册此服务扩展的位置。
