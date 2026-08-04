---
title: PictureRecorder
slug: PictureRecorder-class
---

Records a [Picture] containing a sequence of graphical operations.

To begin recording, construct a [Canvas] to record the commands. To end recording, use the [PictureRecorder.endRecording] method.

## Use with the Flutter framework

The Flutter framework's [RendererBinding] provides a hook for creating [PictureRecorder] objects ([RendererBinding.createPictureRecorder]) that allows tests to hook into the scene creation logic. When creating a [PictureRecorder] and [Canvas] that will be used with a [PictureLayer] as part of the [Scene] in the context of the Flutter framework, consider calling [RendererBinding.createPictureRecorder] instead of calling the [PictureRecorder.new] constructor directly.

This does not apply when using a canvas to generate a bitmap for other purposes, e.g. for generating a PNG image using [Picture.toImage].

## 构造函数

### new

```dart
PictureRecorder()
```

Creates a new idle PictureRecorder. To associate it with a [Canvas] and begin recording, pass this [PictureRecorder] to the [Canvas] constructor.

## 实例属性

### isRecording
no setter
Whether this object is currently recording commands.

Specifically, this returns true if a [Canvas] object has been created to record commands and recording has not yet ended via a call to [endRecording], and false if either this [PictureRecorder] has not yet been associated with a [Canvas], or the [endRecording] method has already been called.

## 实例方法

### endRecording

```dart
Picture endRecording()
```

Finishes recording graphical operations.

Returns a picture containing the graphical operations that have been recorded thus far. After calling this function, both the picture recorder and the canvas objects are invalid and cannot be used further.

