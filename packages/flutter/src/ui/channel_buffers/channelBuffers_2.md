---
title: channelBuffers
slug: channelBuffers-variable
---

用于在引擎与框架之间存储消息的 [ChannelBuffers]。通常，无法被投递的消息会先存储在这里，直到框架能够处理它们。

另请参阅：

- [BinaryMessenger]，通常从这里读取 [ChannelBuffers]。
