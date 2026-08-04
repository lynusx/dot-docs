---
title: PlatformViewCreationParams
slug: PlatformViewCreationParams-class
---

The parameters used to create a [PlatformViewController].

See also:

- [CreatePlatformViewCallback] which uses this object to create a [PlatformViewController].

## 实例属性

### id
The unique identifier for the new platform view.

[PlatformViewController.viewId] should match this id.

### onFocusChanged
Callback invoked when the platform view's focus is changed on the platform side.

The value is true when the platform view gains focus and false when it loses focus.

### onPlatformViewCreated
Callback invoked after the platform view has been created.

### viewType
The unique identifier for the type of platform view to be embedded.

This viewType is used to tell the platform which type of view to associate with the [id].

