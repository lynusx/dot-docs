---
title: TransformEngineLayer
slug: TransformEngineLayer-class
---

变换引擎图层的一个不透明句柄。

此类的实例由 [SceneBuilder.pushTransform] 创建。

{@template dart.ui.sceneBuilder.oldLayerCompatibility}
[SceneBuilder] 方法中的 `oldLayer` 参数只接受由引擎创建的对象。如果传入此类的自定义实现，[SceneBuilder] 将抛出 [AssertionError]。
{@endtemplate}
