---
title: RestorationManager
slug: RestorationManager-class
---

Manages the restoration data in the framework and synchronizes it with the engine.

Restoration data can be serialized out and - at a later point in time - be used to restore the application to the previous state described by the serialized data. Mobile operating systems use the concept of state restoration to provide the illusion that apps continue to run in the background forever: after an app has been backgrounded, the user can always return to it and find it in the same state. In practice, the operating system may, however, terminate the app to free resources for other apps running in the foreground. Before that happens, the app gets a chance to serialize out its restoration data. When the user navigates back to the backgrounded app, it is restarted and the serialized restoration data is provided to it again. Ideally, the app will use that data to restore itself to the same state it was in when the user backgrounded the app.

In Flutter, restoration data is organized in a tree of [RestorationBucket]s which is rooted in the [rootBucket]. All information that the application needs to restore its current state must be stored in a bucket in this hierarchy. To store data in the hierarchy, entities (e.g. [Widget]s) must claim ownership of a child bucket from a parent bucket (which may be the [rootBucket] provided by this [RestorationManager]). The owner of a bucket may store arbitrary values in the bucket as long as they can be serialized with the [StandardMessageCodec]. The values are stored in the bucket under a given restoration ID as key. A restoration ID is a [String] that must be unique within a given bucket. To access the stored value again during state restoration, the same restoration ID must be provided again. The owner of the bucket may also make the bucket available to other entities so that they can claim child buckets from it for their own restoration needs. Within a bucket, child buckets are also identified by unique restoration IDs. The restoration ID must be provided when claiming a child bucket.

When restoration data is provided to the [RestorationManager] (e.g. after the application relaunched when foregrounded again), the bucket hierarchy with all the data stored in it is restored. Entities can retrieve the data again by using the same restoration IDs that they originally used to store the data.

In addition to providing restoration data when the app is launched, restoration data may also be provided to a running app to restore it to a previous state (e.g. when the user hits the back/forward button in the web browser). When this happens, the [RestorationManager] notifies its listeners (added via [addListener]) that a new [rootBucket] is available. In response to the notification, listeners must stop using the old bucket and restore their state from the information in the new [rootBucket].

Some platforms restrict the size of the restoration data. Therefore, the data stored in the buckets should be as small as possible while still allowing the app to restore its current state from it. Data that can be retrieved from other services (e.g. a database or a web server) should not be included in the restoration data. Instead, a small identifier (e.g. a UUID, database record number, or resource locator) should be stored that can be used to retrieve the data again from its original source during state restoration.

The [RestorationManager] sends a serialized version of the bucket hierarchy over to the engine at the end of a frame in which the data in the hierarchy or its shape has changed. The engine caches the data until the operating system needs it. The application is responsible for keeping the data in the bucket always up-to-date to reflect its current state.

## Discussion

Due to Flutter's threading model and restrictions in the APIs of the platforms Flutter runs on, restoration data must be stored in the buckets proactively as described above. When the operating system asks for the restoration data, it will do so on the platform thread expecting a synchronous response. To avoid the risk of deadlocks, the platform thread cannot block and call into the UI thread (where the dart code is running) to retrieve the restoration data. For this reason, the [RestorationManager] always sends the latest copy of the restoration data from the UI thread over to the platform thread whenever it changes. That way, the restoration data is always ready to go on the platform thread when the operating system needs it.

## State Restoration on iOS

To enable state restoration on iOS, a restoration identifier has to be assigned to the [FlutterViewController](/ios-embedder/interface_flutter_view_controller.html). If the standard embedding (produced by `flutter create`) is used, this can be accomplished with the following steps:

1. In the app's directory, open `ios/Runner.xcodeproj` with Xcode. 2. Select `Main.storyboard` under `Runner/Runner` in the Project Navigator on the left. 3. Select the `Flutter View Controller` under `Flutter View Controller Scene` in the view hierarchy. 4. Navigate to the Identity Inspector in the panel on the right. 5. Enter a unique restoration ID in the provided field. 6. Save the project.

## Development with hot restart and hot reload

Changes applied to your app with hot reload and hot restart are not persisted on the device. They are lost when the app is fully terminated and restarted, e.g. by the operating system. Therefore, your app may not restore correctly during development if you have made changes and applied them with hot restart or hot reload. To test state restoration, always make sure to fully re-compile your application (e.g. by re-executing `flutter run`) after making a change.

## Testing State Restoration

{@template flutter.widgets.RestorationManager}
To test state restoration on Android: 1. Turn on "Don't keep activities", which destroys the Android activity as soon as the user leaves it. This option should become available when Developer Options are turned on for the device. 2. Run the code sample on an Android device. 3. Create some in-memory state in the app on the phone, e.g. by navigating to a different screen. 4. Background the Flutter app, then return to it. It will restart and restore its state.

To test state restoration on iOS: 1. Open `ios/Runner.xcworkspace/` in Xcode. 2. (iOS 14+ only): Switch to build in profile or release mode, as launching an app from the home screen is not supported in debug mode. 2. Press the Play button in Xcode to build and run the app. 3. Create some in-memory state in the app on the phone, e.g. by navigating to a different screen. 4. Background the app on the phone, e.g. by going back to the home screen. 5. Press the Stop button in Xcode to terminate the app while running in the background. 6. Open the app again on the phone (not via Xcode). It will restart and restore its state.
{@endtemplate}

See also:

- [ServicesBinding.restorationManager], which holds the singleton instance of the [RestorationManager] for the currently running application.
- [RestorationBucket], which make up the restoration data hierarchy.
- [RestorationMixin], which uses [RestorationBucket]s behind the scenes to make [State] objects of [StatefulWidget]s restorable.

## 构造函数

### new

```dart
RestorationManager()
```

Construct the restoration manager and set up the communications channels with the engine to get restoration messages (by calling [initChannels]).

## 实例属性

### isReplacing
no setter
Returns true for the frame after [rootBucket] has been replaced with a new non-null bucket.

When true, entities should forget their current state and restore their state according to the information in the new [rootBucket].

The [RestorationManager] informs its listeners (added via [addListener]) when this flag changes from false to true.

### rootBucket
no setter
The root of the [RestorationBucket] hierarchy containing the restoration data.

Child buckets can be claimed from this bucket via [RestorationBucket.claimChild]. If the [RestorationManager] has been asked to restore the application to a previous state, these buckets will contain the previously stored data. Otherwise the root bucket (and all children claimed from it) will be empty.

The [RestorationManager] informs its listeners (added via [addListener]) when the value returned by this getter changes. This happens when new restoration data has been provided to the [RestorationManager] to restore the application to a different state. In response to the notification, listeners must stop using the old root bucket and obtain the new one via this getter ([rootBucket] will have been updated to return the new bucket just before the listeners are notified).

The restoration data describing the current bucket hierarchy is retrieved asynchronously from the engine the first time the root bucket is accessed via this getter. After the data has been copied over from the engine, this getter will return a [SynchronousFuture], that immediately resolves to the root [RestorationBucket].

The returned [Future] may resolve to null if state restoration is currently turned off.

See also:

- [RootRestorationScope], which makes the root bucket available in the [Widget] tree.

## 实例方法

### flushData

```dart
void flushData()
```

Called to manually flush the restoration data to the engine.

A change in restoration data is usually accompanied by scheduling a frame (because the restoration data is modified inside a [State.setState] call, because it is usually something that affects the interface). Restoration data is automatically flushed to the engine at the end of a frame. As a result, it is uncommon to need to call this method directly. However, if restoration data is changed without triggering a frame, this method must be called to ensure that the updated restoration data is sent to the engine in a timely manner. An example of such a use case is the [Scrollable], where the final scroll offset after a scroll activity finishes is determined between frames without scheduling a new frame.

Calling this method is a no-op if a frame is already scheduled. In that case, the restoration data will be flushed to the engine at the end of that frame. If this method is called and no frame is scheduled, the current restoration data is directly sent to the engine.

### handleRestorationUpdateFromEngine

```dart
void handleRestorationUpdateFromEngine({
  required bool enabled,
  required Uint8List? data,
})
```

Called by the [RestorationManager] on itself to parse the restoration information obtained from the engine.

The `enabled` parameter indicates whether the engine wants to receive restoration data. When `enabled` is false, state restoration is turned off and the [rootBucket] is set to null. When `enabled` is true, the provided restoration `data` will be parsed into a new [rootBucket]. If `data` is null, an empty [rootBucket] will be instantiated.

Subclasses in test frameworks may call this method at any time to inject restoration data (obtained e.g. by overriding [sendToEngine]) into the [RestorationManager]. When the method is called before the [rootBucket] is accessed, [rootBucket] will complete synchronously the next time it is called.

### initChannels

```dart
void initChannels()
```

Sets up the method call handler for [SystemChannels.restoration].

This is called by the constructor to configure the communications channel with the Flutter engine to get restoration messages.

Subclasses (especially in tests) can override this to avoid setting up that communications channel, or to set it up differently, as necessary.

### scheduleSerializationFor

```dart
void scheduleSerializationFor(RestorationBucket bucket)
```

Called by a [RestorationBucket] to request serialization for that bucket.

This method is called by a bucket in the hierarchy whenever the data in it or the shape of the hierarchy has changed.

Calling this is a no-op when the bucket is already scheduled for serialization.

It is exposed to allow testing of [RestorationBucket]s in isolation.

### sendToEngine

```dart
Future<void> sendToEngine(Uint8List encodedData)
```

Called by the [RestorationManager] on itself to send the provided encoded restoration data to the engine.

The `encodedData` describes the entire bucket hierarchy that makes up the current restoration data.

Subclasses in test frameworks may override this method to capture the restoration data that would have been send to the engine. The captured data can be re-injected into the [RestorationManager] via the [handleRestorationUpdateFromEngine] method to restore the state described by the data.

### unscheduleSerializationFor

```dart
void unscheduleSerializationFor(RestorationBucket bucket)
```

Called by a [RestorationBucket] to unschedule a request for serialization.

This method is called by a bucket in the hierarchy whenever it no longer needs to be serialized (e.g. because the bucket got disposed).

It is safe to call this even when the bucket wasn't scheduled for serialization before.

It is exposed to allow testing of [RestorationBucket]s in isolation.

