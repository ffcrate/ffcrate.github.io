# .NET MaUI – FFCrate 互联网档案馆的存檔,存档日期2013-09-02.

移植 Shell 路由，保留页面参数、命令和平台权限。

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `ContentPage, Binding, ICommand` | `Node, Scope, Action` |
| `Shell.Current.GoToAsync, QueryProperty` | `NavigationStack, Router, DeepLinks` |
| `MauiProgram.Services, INotifyPropertyChanged` | 服务,外部商店 |
| `Handler, Essentials, OnResume` | `system requests, host lifecycle` |

## 移植步骤

将一个屏幕移动到相同的输入数据。

### XAML 、 绑定和命令

Render the current count, increment with Add and return to zero with Reset. The actions mutate the count owned by this screen.

```xaml
<VerticalStackLayout xmlns="http://schemas.microsoft.com/dotnet/2021/maui">
  <Label Text="{Binding Count, StringFormat='Count {0}'}" />
  <Button Text="Add" Command="{Binding AddCommand}" />
  <Button Text="Reset" Command="{Binding ResetCommand}" />
</VerticalStackLayout>
```

`two_button_counter.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn counter_with_reset(cx: &mut Scope<'_>) -> Node {
    let count = use_state(|| 0u32);
    let add = on_press(|e| count.update(e, |count| count.saturating_add(1)));
    let reset = on_press(|e| count.set(e, 0));
    view! {
        <View>
            <Text text={format!("Count {}", count.get())}/>
            <Button action={add} label="Add"/>
            <Button action={reset} label="Reset"/>
        </View>
    }
}
```

**检查修改**

Press Add twice, then Reset. The counter shows 2 and then 0.

### 贝壳、标签和URI

保存历史和 Shell 设置。 Tabs 以应用程序的状态及其自己的导航区域为代表 。

`route_params.rs`

```rust
use ffcrate::{Node, View, file_routes, routing, view};

// index.rs exports PAGE = "orders"; orders/[id].rs exports PAGE = "order".
file_routes!("examples/migration_routes", ROUTES, &'static str);

fn screen(view: &View) -> Node {
    let title = match routing::recognize(ROUTES, &view.route) {
        Some(route) => match route
            .param("id")
            .and_then(|id| id.parse::<u64>().ok())
            .filter(|id| *id > 0)
        {
            Some(id) => format!("Order {id}"),
            None if route.route.page == "orders" => "Orders".to_owned(),
            None => "Order not found".to_owned(),
        },
        None => "Page not found".to_owned(),
    };
    view! { <Heading level={1} text={title} /> }
}
```

**检查修改**

直接打开URI,并从标签中重现.

### DI和所报告的属性

设置端口类型和生命区域,将 ViewModel 通用调用减少为通常的 Rust 类型。使用稳定的图像订阅 ViewModel 。

`services.rs`

```rust
use ffcrate::{Node, hooks::Scope, view};
use std::rc::Rc;

struct WorkspaceName(&'static str);

fn workspace(cx: &mut Scope<'_>) -> Node {
    let label = cx
        .use_service::<WorkspaceName>()
        .map_or("Personal", |name| name.0);
    view! { <Text text={label} /> }
}

fn project(cx: &mut Scope<'_>) -> Node {
    cx.provide_services(
        |services| services.insert(Rc::new(WorkspaceName("Design"))),
        |cx| cx.child("workspace", workspace),
    )
}
```

**检查修改**

用测试替换服务, 检查层中绑定的能见度.

[示例参考](/zh-hans/libraries/hooks/#api)

### 处理器、权限和寿命周期

只传输应用程序使用的方法。 要拒绝并返回背景, 需要单独进行可观察到的转换 。

`system_capability.rs`

```rust
use ffcrate::system::{Operation, Reply, Request, Status};

fn capabilities(action_id: u64) -> Request {
    Request::capabilities(action_id)
}

fn result(encoded: &str, operation: Operation) -> Result<bool, String> {
    let reply = Reply::decode(encoded).ok_or("Invalid host reply")?;
    if reply.status != Status::Ready {
        return Err(reply
            .message()
            .unwrap_or("Operation unavailable")
            .to_owned());
    }
    Ok(reply.supports(operation))
}
```

**检查修改**

在两个主机上检查操作请求,并从系统设置返回.

23,319 GitHub 星等为2026-12-04. [指标来源](https://github.com/dotnet/maui).

## 与 FFCrate 的比较

### 一般介绍

#### `.NET MAUI`

.NETMAUI使用常见的XAML/C#控制器和平台处理器.

[项目文档](https://learn.microsoft.com/en-us/dotnet/maui/what-is-maui)

#### FFCrate

FFCrate支持JSX - 类似于FRust的Canvas和DOM的标记. 主机使用系统API,货物包根据期望的能力选择.

[FFCrate 文档](/zh-hans/libraries/core/)

### 路线和系统活动

#### `.NET MAUI`

MAUI Shell将过渡连接到URI,堆栈,制表板和面板.

[项目文档](https://learn.microsoft.com/en-us/dotnet/maui/fundamentals/shell/)

#### FFCrate

NavigationStack FFCrate存储每个路由记录的状态,深层链接通过一个打字的路由,可以等待用户进入.

[FFCrate 文档](/zh-hans/libraries/routing/)

## 记录原有行为

删除 XAML 版式, 处理器, BindableProperty, Shell 路由和注册服务 。 单独列出有条件的目标 。

## 移植视图

将 XAML 传输到节点和样式角色。 命令到 Action, 绑定到清晰的道具和快照, Shell 到堆栈。 系统函数到主机接口 。

## 数据与宿主

保留后端.NET或执行相同的 HTTP 合同。对于首选项/安全套件,通过签署更新规则共享共享密钥、数据库和机密。

## 比较两个版本

请检查access-date=中的日期值 (帮助) 用键盘检查条目,任务激活,恢复,堆栈深度在Back上,并用上一个版本安装应用程序.

[项目文档](https://learn.microsoft.com/en-us/dotnet/maui/what-is-maui)

## 库与工具

- [SQLite](/zh-hans/migrate/maui/sqlite/index.md)
- [WinUI / Windows 应用程序 SDK](/zh-hans/migrate/maui/winui/index.md)
- [SkiaSharp](/zh-hans/migrate/maui/skia-sharp/index.md)
- [sqlite-net-pcl](/zh-hans/migrate/maui/sqlite-net/index.md)
- [社区工具. Mvvm / Maui](/zh-hans/migrate/maui/community-toolkit/index.md)
- [. NET MaUI 壳牌公司](/zh-hans/migrate/maui/maui-shell/index.md)
