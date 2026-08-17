---
title: FocusSemanticEvent
slug: FocusSemanticEvent-class
---

用于移动无障碍焦点的事件。

通常不建议使用此 API，因为它可能打破用户对无障碍焦点工作方式的预期，因此使用时必须格外谨慎。

一种可能的使用场景：例如，当前获得焦点的渲染对象被另一个渲染对象替换。总体而言，应尽量避免这种设计；如果无法避免，则可能需要将焦点重新设置到新添加的渲染对象上。

一个不推荐的示例：当新的弹出框或下拉菜单打开时，在这些情况下移动焦点可能会使用户感到困惑，反而降低了无障碍可用性。

{@tool snippet}

以下代码片段展示了如何请求将焦点设置到某个组件上。

```dart
class MyWidget extends StatefulWidget {
  const MyWidget({super.key});

  @override
  State<MyWidget> createState() => _MyWidgetState();
}

class _MyWidgetState extends State<MyWidget> {
  final GlobalKey mykey = GlobalKey();

  @override
  void initState() {
    super.initState();
    // 使用 addPostFrameCallback，因为更改焦点需要等待组件完成渲染。
    WidgetsBinding.instance.addPostFrameCallback((_) {
      mykey.currentContext?.findRenderObject()?.sendSemanticsEvent(const FocusSemanticEvent());
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('example'),
      ),
      body: Column(
        children: <Widget>[
          const Text('Hello World'),
          const SizedBox(height: 50),
          Text('set focus here', key: mykey),
        ],
      ),
    );
  }
}
```

{@end-tool}

目前仅支持 Android 和 iOS。

## 构造函数

### new

```dart
const FocusSemanticEvent()
```

构造一个由平台触发焦点变化的事件。
