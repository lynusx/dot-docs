---
title: LocalHistoryRoute
slug: LocalHistoryRoute-mixin
---

一个供路由使用的 mixin,用于通过弹出（pop）一个列表来在内部处理返回导航。

当 [Navigator] 被要求弹出（pop）时,当前路由会获得一个在内部处理该弹出操作的机会。如果 [LocalHistoryRoute] 的本地历史记录条目列表非空,它就会在内部处理该弹出操作。此时不会移除当前路由,而是从列表中移除最近添加的 [LocalHistoryEntry],并调用其 [LocalHistoryEntry.onRemove]。

另请参阅：

- [Route],其中记录了 `T` 泛型类型参数的含义。

## 实例方法

### addLocalHistoryEntry

```dart
void addLocalHistoryEntry(LocalHistoryEntry entry)
```

向该路由添加一个本地历史记录条目。

当被要求弹出（pop）时,如果该路由存在任何本地历史记录条目,该路由会通过移除最近添加的本地历史记录条目来在内部处理该弹出操作。

给定的本地历史记录条目不能已经属于另一个本地历史记录路由。

{@tool snippet}

下面的示例是一个包含两个页面的应用：`HomePage` 和 `SecondPage`。`HomePage` 可以导航到 `SecondPage`。

`SecondPage` 使用 [LocalHistoryEntry] 在该页面内实现本地导航。按下"show rectangle"会显示一个红色矩形,并添加一个本地历史记录条目。此时,按下"< back"按钮会弹出最新的路由,也就是这个本地历史记录条目,红色矩形随之消失。再次按下"< back"按钮会再次弹出最新的路由,也就是 `SecondPage` 本身。因此,第二次按下会导航回 `HomePage`。

```dart
class App extends StatelessWidget {
  const App({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      initialRoute: '/',
      routes: <String, WidgetBuilder>{
        '/': (BuildContext context) => const HomePage(),
        '/second_page': (BuildContext context) => const SecondPage(),
      },
    );
  }
}

class HomePage extends StatefulWidget {
  const HomePage({super.key});

  @override
  State<HomePage> createState() => _HomePageState();
}

class _HomePageState extends State<HomePage> {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Center(
        child: Column(
          mainAxisSize: MainAxisSize.min,
          children: <Widget>[
            const Text('HomePage'),
            // Press this button to open the SecondPage.
            ElevatedButton(
              child: const Text('Second Page >'),
              onPressed: () {
                Navigator.pushNamed(context, '/second_page');
              },
            ),
          ],
        ),
      ),
    );
  }
}

class SecondPage extends StatefulWidget {
  const SecondPage({super.key});

  @override
  State<SecondPage> createState() => _SecondPageState();
}

class _SecondPageState extends State<SecondPage> {

  bool _showRectangle = false;

  Future<void> _navigateLocallyToShowRectangle() async {
    // This local history entry essentially represents the display of the red
    // rectangle. When this local history entry is removed, we hide the red
    // rectangle.
    setState(() => _showRectangle = true);
    ModalRoute.of(context)?.addLocalHistoryEntry(
        LocalHistoryEntry(
            onRemove: () {
              // Hide the red rectangle.
              setState(() => _showRectangle = false);
            }
        )
    );
  }

  @override
  Widget build(BuildContext context) {
    final Widget localNavContent = _showRectangle
      ? Container(
          width: 100.0,
          height: 100.0,
          color: Colors.red,
        )
      : ElevatedButton(
          onPressed: _navigateLocallyToShowRectangle,
          child: const Text('Show Rectangle'),
        );

    return Scaffold(
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: <Widget>[
            localNavContent,
            ElevatedButton(
              child: const Text('< Back'),
              onPressed: () {
                // Pop a route. If this is pressed while the red rectangle is
                // visible then it will pop our local history entry, which
                // will hide the red rectangle. Otherwise, the SecondPage will
                // navigate back to the HomePage.
                Navigator.of(context).pop();
              },
            ),
          ],
        ),
      ),
    );
  }
}
```

{@end-tool}

### removeLocalHistoryEntry

```dart
void removeLocalHistoryEntry(LocalHistoryEntry entry)
```

从该路由中移除一个本地历史记录条目。

该条目的 [LocalHistoryEntry.onRemove] 回调（如果有）会被同步调用。
