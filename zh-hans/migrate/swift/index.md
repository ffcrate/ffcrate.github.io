# 闪光/闪光UI FFCrate

移植一个 SwiftUI 页面的状态和绑定，将系统服务放在明确的适配器后面。

## Migration examples

- [Filter favorite places](/zh-hans/migrate/swift/favorite-places/index.md)

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `View, body, ViewBuilder` | 视图 !, 节点, Rust 参数 |
| `@State, @Binding, @Observable` | 范围 :: use_state,动作和照片 |
| `@Environment, EnvironmentObject` | `Context<T>, Services` |
| `.task(id:), onDisappear, Task` | 工作间, 效果与清洁, 结果 |
| `ForEach(id:), List, LazyVStack` | 稳定节点密钥、 闪光列表、 虚拟窗口 |
| `NavigationPath, sheet, navigationDestination` | 导航软件包和对话框/ Bottom Sheet |
| `UIHostingController, NSHostingView, representable` | 嵌入式及其本土适配器 |
| `@Query, ModelContext, NSManagedObjectContext` | ffcrate-db, SQL, 模型快照 |

## 移植步骤

将一个屏幕移动到相同的输入数据。

### SwiftUI 视图和视图构建器

Pass a title and an urgent flag. Both rows show the title and add Urgent only when the flag is true.

```swift
import SwiftUI

struct OrderRow: View {
    let title: String
    let urgent: Bool

    var body: some View {
        HStack {
            Text(title)
            if urgent { Text("Urgent") }
        }
    }
}
```

`composition.rs`

```rust
use ffcrate::{Node, view};

fn order_row(title: &str, urgent: bool) -> Node {
    view! {
        <Row class="items-center gap-2">
            <Text text={title}/>
            {if urgent { <Text text="Urgent"/> }}
        </Row>
    }
}
```

**检查修改**

Toggle the flag and keep the enclosing row identity unchanged.

### 国家、约束和观察

使可变值的拥有者明确。 给海报以快照和录制动作, 而不是绑定, 通过外部商店观察到的大对象 。

`use_state.rs`

```rust
use ffcrate::{Node, component, view};

#[component]
fn counter() -> Node {
    let count = use_state(|| 0_u32);
    let add = on_press(|event| {
        count.update(event, |value| value.saturating_add(1));
    });
    view! { <Button action={add} label={format!("Count {}", count.get())} /> }
}
```

**检查修改**

两种屏幕可以独立地更改其过滤器.

[示例参考](/zh-hans/libraries/hooks/#api)

### 环境和依赖性

将显示设置与应用程序服务分开。 对于嵌入式上下文, 请保存最近的提供者规则和备份值 。

`context.rs`

```rust
use ffcrate::{
    Node, component,
    hooks::{Context, Scope},
    view,
};

static WORKSPACE: Context<&'static str> = Context::new("example.workspace", || "Unassigned");

#[component]
fn badge(cx: &mut Scope<'_>) -> Node {
    let workspace = use_context(&WORKSPACE);
    view! { <Text text={*workspace} /> }
}

#[component]
fn page(cx: &mut Scope<'_>) -> Node {
    let personal = use_state(|| false);
    let switch = on_press(|event| personal.update(event, |value| !value));
    let workspace = if *personal.get() { "Personal" } else { "Team" };
    let badge = cx.provide_context(&WORKSPACE, workspace, |cx| cx.child("badge", badge));
    view! {
        <View class="gap-2">
            {badge}
            <Button action={switch} label="Switch workspace" />
        </View>
    }
}
```

**检查修改**

在切换班次时比较外部和内部提供者.

[示例参考](/zh-hans/libraries/hooks/#api)

### 任务、取消和主要代理

使用登录ID创建命令。 背景工作会发送自有的有效载荷。 场景处理器只应用实际事件 。

`worklets.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

// Register the worker implementation under this ID in the host.
const PROGRAM: u64 = 39_202;

#[component]
fn calculate(cx: &mut Scope<'_>) -> Node {
    let status = use_state(|| "Idle".to_owned());
    let worker = use_worklet(PROGRAM);
    let run = on_press(|event| {
        status.set(event, "Running".to_owned());
        worker.spawn(event);
        worker.run(event, "48");
    });
    let cancel = on_press(|event| worker.cancel(event));
    cx.on_worklet(&worker, |event| match event.action.kind {
        ActionKind::WorkletProgress
        | ActionKind::WorkletSucceeded
        | ActionKind::WorkletFailed => status.set(event, event.action.value.clone()),
        ActionKind::WorkletCancelled => status.set(event, "Cancelled".to_owned()),
        _ => {}
    });
    view! {
        <View class="gap-2">
            <Text text={status.get()} />
            <Row class="gap-2">
                <Button action={run} label="Calculate" />
                <Button action={cancel} label="Cancel" />
            </Row>
        </View>
    }
}
```

**检查修改**

在任务结束前走开,并与其他输入重开屏幕.

[示例参考](/zh-hans/libraries/hooks/#api)

### 查找、列表和身份

借用域名 ID。 对于刷新动作和组合, 请分别描述行为和焦点 。

`flash_list.rs`

```rust
use ffcrate::{FlashItem, Node, hooks::Scope, view};

fn flash_list(_cx: &mut Scope<'_>) -> Node {
    let items = (1..=50).map(|i| FlashItem::new(i, format!("Project {i:02}"), "Design"));
    view! { <FlashList key={13} height={160.0} row_height={38.0} overscan={2} items={items}/> }
}
```

**检查修改**

移动行,更改动态类型,并检查卷轴到原条目.

[示例参考](/zh-hans/components/flash-list/)

### 导航软件和演示文稿

将 NavigationPath 值匹配到堆栈记录,工作表匹配到单个层状态。使用可核查的参数解码路由。

`routing.rs`

```rust
use ffcrate::{NavigationStack, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let window = cx.window();
    let open = on_press(|e| {
        NavigationStack::load(e.model, window, "orders", "/orders/").push(e.model, "/orders/42/");
    });
    let back = on_press(|e| {
        NavigationStack::load(e.model, window, "orders", "/orders/").pop(e.model);
    });
    let stack = NavigationStack::load(cx.model(), window, "orders", "/orders/");
    let detail = stack.can_pop();
    let page = stack.current();
    let (action, caption) = if detail {
        (back, "Back to")
    } else {
        (open, "Open Project Atlas")
    };

    stack.render(|screen| {
        let input = if detail {
            view! { <Spacer/> }
        } else {
            view! { <Input key={screen.key(1)} placeholder="List draft"/> }
        };
        view! {
            <Column gap={8.0}>
                <Text text={page.route()}/>{input}
                <Button key={action} action={action} label={caption}/>
            </Column>
        }
    })
}
```

**检查修改**

打开记录和工作表,按反向顺序关闭,检查草稿的回收情况.

[示例参考](/zh-hans/libraries/routing/)

### UIKit、 AppKit 和主机

确定谁负责生命周期、大小和无障碍。在褐色场,在容器中处理场景命令,并明确输入边框信息。

`host_command.rs`

```rust
enum Command {
    OpenOrder(u64),
    Cancel,
}

fn decode(name: &str, payload: &str) -> Option<Command> {
    match name {
        "open-order" => Some(Command::OpenOrder(payload.parse().ok()?)),
        "cancel" if payload.is_empty() => Some(Command::Cancel),
        _ => None,
    }
}
```

**检查修改**

关闭窗口时检查内置屏幕的插入,焦点和关闭.

### SwiftData 和核心数据

通过版本格式导出商业价值并明确链接ID。 对于新方案, 请检查交易中的迁移 。

`sql.rs`

```rust
#[cfg(feature = "db")]
use ffcrate::db::{
    Connection, Error, Migration,
    query::{Column, Table},
};

#[cfg(feature = "db")]
const ORDERS: Table = Table::new("orders");
#[cfg(feature = "db")]
const ID: Column<i64> = ORDERS.column("id");
#[cfg(feature = "db")]
const TITLE: Column<String> = ORDERS.column("title");

#[cfg(feature = "db")]
fn import_order(db: &mut Connection, id: i64, title: &str) -> Result<(), Error> {
    db.migrate(&[Migration {
        version: 1,
        sql: "CREATE TABLE orders (id INTEGER PRIMARY KEY, title TEXT NOT NULL);",
    }])?;
    let update = ORDERS.update(ID.eq(id), [TITLE.set(title)]);
    let insert = ORDERS.insert([ID.set(id), TITLE.set(title)]);
    db.transaction(|db| {
        if db.apply(&update)? == 0 {
            db.apply(&insert)?;
        }
        Ok(())
    })
}

#[cfg(feature = "db")]
fn lookup(db: &mut Connection, id: i64) -> Result<Option<String>, Error> {
    let order_title = ORDERS.query().filter(ID.eq(id)).select(TITLE);
    Ok(db.fetch(&order_title)?.into_iter().next())
}
```

**检查修改**

打开旧关系数据的副本并重复导入.

70,664 GitHub → 2026-12-04. [指标来源](https://github.com/swiftlang/swift) 图中的斯威夫特星等.

## 与 FFCrate 的比较

### 不同操作系统的共同接口

#### `Swift / SwiftUI`

SwiftUI描述了声明式的表示,并将其与苹果平台上的可观察模型联系起来.

[项目文档](https://developer.apple.com/documentation/swiftui/)

#### FFCrate

FFCrate允许您在Windows,Android和浏览器上重新使用Rust树和模型,在平台适配器中保存苹果系统的调用.

[FFCrate 文档](/zh-hans/libraries/core/)

### 过渡地位

#### `Swift / SwiftUI`

SwiftUI将状态绑定为代表身份,并提供自己的导航堆栈.

[项目文档](https://developer.apple.com/documentation/swiftui/navigationstack)

#### FFCrate

在FFCrate中,每次路由访问的状态都是单独的堆栈记录,将编辑器从GlobalId移动到层间会保存一份.

[FFCrate 文档](/zh-hans/libraries/routing/)

## 记录原有行为

标记状态, 绑定, 观察, 环境, 导航Stack, 和 SwiftData。 任务取消时写下, 命令需要 MainActor, 以及文档的存储方式 。

## 移植视图

描述节点屏幕和场景事件 。 绑定同时想象数据与动作。 在嵌入树的边缘放置上下文或 Services::scope 。 请将 UIKit/ AppKit 绑定在表面所有者身上 。

## 数据与宿主

请让 SwiftAPI 在 Xcode- 目标中拥有权限和授权, 并明确熟练地通过 FFI 边框值。 请根据 OS 版本检查 API 的可用性 。

## 比较两个版本

在iPhone和macOS上,如果需要在两个系统上构建,请检查Voice Over,动态类型,键盘,深链接,关闭窗口时取消.

[项目文档](https://developer.apple.com/documentation/swiftui)

## 库与工具

- [阿拉摩火( 阿拉摩火)](/zh-hans/migrate/swift/alamofire/index.md)
- [SDWebImage](/zh-hans/migrate/swift/sdwebimage/index.md)
- [国王渔民](/zh-hans/migrate/swift/kingfisher/index.md)
- [SnapKit](/zh-hans/migrate/swift/snapkit/index.md)
- [可编译的架构](/zh-hans/migrate/swift/swift-tca/index.md)
- [Swift 软件包管理器](/zh-hans/migrate/swift/swift-package-manager/index.md)
- [AppKit](/zh-hans/migrate/swift/appkit/index.md)
- [AVFoundation](/zh-hans/migrate/swift/avfoundation/index.md)
- [组合](/zh-hans/migrate/swift/combine/index.md)
- [核心数据](/zh-hans/migrate/swift/core-data/index.md)
- [斯威夫特货币](/zh-hans/migrate/swift/swift-concurrency/index.md)
- [快速观测](/zh-hans/migrate/swift/swift-observation/index.md)
- [SwiftData](/zh-hans/migrate/swift/swiftdata/index.md)
- [UIKit](/zh-hans/migrate/swift/uikit/index.md)
