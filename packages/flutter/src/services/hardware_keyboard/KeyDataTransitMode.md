---
title: KeyDataTransitMode
slug: KeyDataTransitMode-enum
---

按键消息信息的传递方式。

此枚举已被弃用，将来会被移除。目前没有计划提供直接的替代方案，因为一旦 [RawKeyEvent] 及相关 API 被移除，此枚举也将不再需要。

不同的平台使用不同的方法、类和模型来告知框架原生按键事件，这被称为"传输模式"（transit mode）。

框架必须确定当前平台实现的是哪种传输模式，并据此做出相应行为（例如在必要时转换和合成事件）。与键盘相关的单元测试可能也需要模拟各种传输模式下的平台。

当前平台的传输模式由 [KeyEventManager] 在应用启动时推断得出。

另请参阅：

- [KeyEventManager]，用于推断当前平台的传输模式，并指导按键消息如何分发。
- [debugKeyEventSimulatorTransitModeOverride]，用于覆盖模拟按键事件时所使用的传输模式。
- [KeySimulatorTransitModeVariant]，一种在组件测试中更简便地设置 [debugKeyEventSimulatorTransitModeOverride] 的方式。

## 枚举值

### rawKeyData

按键事件信息以原始按键数据的形式传递。

原始按键数据是平台原生按键事件信息，以 JSON 形式通过方法通道发送，随后被解释为 [RawKeyEventData] 的某个平台子类。

如果当前传输模式为 [rawKeyData]，原始按键数据会同时被转换为 [KeyMessage.events] 和 [KeyMessage.rawEvent]。

### keyDataThenRawKeyData

按键事件信息先以转换后的按键数据形式传递，随后再传递原始按键数据。

按键数据（[ui.KeyData]）是从平台原生按键事件信息转换而来的标准化事件流，通过嵌入层 API 发送。其事件模型在 [HardwareKeyboard] 中有描述。

原始按键数据是平台原生按键事件信息，以 JSON 形式通过方法通道发送，由 [RawKeyEventData] 的子类负责解释。

如果当前传输模式为 [keyDataThenRawKeyData]，则 [KeyEventManager] 会将 [ui.KeyData] 用于 [KeyMessage.events]，将原始数据用于 [KeyMessage.rawEvent]。
</content>
