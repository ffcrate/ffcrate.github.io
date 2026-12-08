# Kotlin / Android → FFCrate 双倍径向 双倍径向 双倍径向 双倍径向 双倍径向 双倍径向

移植 Compose 页面，保留提升后的状态归属，并检查 Android 返回键和输入法。

## Migration examples

- [Count glasses of water](/zh-hans/migrate/kotlin/water-counter/index.md)

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `@Composable, Modifier, LazyColumn` | 查看、节点团队、虚拟列表 |
| `rememberSaveable, StateFlow, ViewModel` | use_state 和外部图像 |
| `LaunchedEffect, CoroutineScope, collectLatest` | use_effect, 工作间, 取消 |
| `NavController, SavedStateHandle, Intent` | 导航系统、深链、记录模式 |
| `ActivityResult, AndroidManifest, lifecycle` | `Request, Reply, BuildProperties` |
| `@Dao, RoomDatabase, Migration` | ffcrate-db 和 输入 SQL |

## 移植步骤

将一个屏幕移动到相同的输入数据。

### 可编译和修改器

Receive the same short list of records with id and title. Give each row its record ID where the UI API takes a key.

```kotlin
import androidx.compose.foundation.layout.Column
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.key

data class Order(val id: Long, val title: String)

@Composable
fun Orders(orders: List<Order>) {
    Column { orders.forEach { order -> key(order.id) { Text(order.title) } } }
}
```

`order_rows.rs`

```rust
use ffcrate::{Node, view};

fn orders(rows: &[(u64, &str)]) -> Node {
    let rows = rows
        .iter()
        .map(|&(id, title)| view! { <Text key={id} text={title}/> });
    view! { <View>{rows}</View> }
}
```

**检查修改**

Reorder two records with the same title and check that their identities stay distinct.

### 记住和查看模式

把临时草稿放入范围,从外部来源恢复正在经历的娱乐活动的数据.

`use_sync_external_store.rs`

```rust
use ffcrate::{
    Node, component,
    hooks::{Scope, StoreSignal},
    view,
};
use std::cell::{Cell, RefCell};

thread_local! {
    static REVISION: Cell<u32> = const { Cell::new(0) };
    static LISTENER: RefCell<Option<StoreSignal>> = const { RefCell::new(None) };
}

// A single subscription for this example. Use a listener map for multiple mounts.
#[component]
fn status(cx: &mut Scope<'_>) -> Node {
    let revision = use_sync_external_store(
        (),
        |signal| {
            LISTENER.with_borrow_mut(|listener| *listener = Some(signal));
            Box::new(|| LISTENER.with_borrow_mut(|listener| *listener = None))
        },
        || REVISION.get(),
        || 0,
    );
    let refresh = on_press(|_| {
        REVISION.set(REVISION.get().saturating_add(1));
        LISTENER.with_borrow(|listener| {
            if let Some(signal) = listener {
                signal.notify();
            }
        });
    });
    view! { <Button action={refresh} label={format!("Revision {revision}")} /> }
}
```

**检查修改**

将屏幕转动并恢复活动与路由更改分开.

[示例参考](/zh-hans/libraries/hooks/#api)

### 发射效果和皮层

将操作结果与主机的生命周期分开,让发射ID和进度消息属于特定区域.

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

离开屏幕, 确保后期结果不会取代新的结果 。

[示例参考](/zh-hans/libraries/hooks/#api)

### 导航、 意图和背面

移动设置和保存的状态 。 Android Intent direct to the typed 剖析链接和当前场景 。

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

以键盘检查返回,正常输出和冷发射.

[示例参考](/zh-hans/libraries/routing/)

### 许可和生命周期

将显示和主机操作合并到一个解析方案。请指定禁用/拒绝/不支持和应用程序返回处理。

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

在第一次启动时,拒绝许可,然后通过设置打开.

### 房间和保存的版本

上传旧的策略, 并用参数移动 DAO 查询。 明确设定在犯罪后通知观察者的时间 。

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

Check将制作副本与上一个版本一起更新.

23,598 GitHub → Jetpack 2026-12-04. [指标来源](https://github.com/android/compose-samples) 喷气包制成样品.

## 与 FFCrate 的比较

### 尺寸、部件和条件

#### `Kotlin / Android`

Jetpack Compose使用可堆叠器,修饰器,以及Android应用状态数据.

[项目文档](https://developer.android.com/compose)

#### FFCrate

FFCrate通过Rust特性收集Video和Node,并将其应用于Android,iOS,桌面和Web的整体模型.

[FFCrate 文档](/zh-hans/libraries/layout/)

### 系统挑战

#### `Kotlin / Android`

AndroidX WorkManager在系统限制下处理延迟工作.

[项目文档](https://developer.android.com/develop/background-work/background-tasks/persistent)

#### FFCrate

FFCrate将过程的工作与OS的计划任务分开,场景可以通过打字消息接收结果,保持窗口与任务管理器的分离.

[FFCrate 文档](/zh-hans/libraries/worklets/)

## 记录原有行为

选择带有状态和房间文件的活动/碎片。 点击后堆栈、 保存的Instance State、 窗口设置和 WorkManager 动作 。

## 移植视图

用节点和钩子替换可堆肥或XML,用清晰的快照记住Saveable,NavHost用导航Stack和打字的路由. Android活动离开生命周期,返回和权限.

## 数据与宿主

Flow, Room, and WorkManager通过键入事件,SQLite,和OS任务采取独立步骤. 权限和意图过滤器保存在Android绑定旁边.

## 比较两个版本

检查角落, 冷从 Intent, IME 开始, 处理死亡, 获得背景工作, 和 TalkBack on Android 上.

[项目文档](https://developer.android.com/compose)

## 库与工具

- [反转/ OkHttp](/zh-hans/migrate/kotlin/retrofit/index.md)
- [匕首/ 希尔特](/zh-hans/migrate/kotlin/hilt/index.md)
- [Ktor 客户端](/zh-hans/migrate/kotlin/ktor/index.md)
- [科特林科罗提内斯/流动](/zh-hans/migrate/kotlin/kotlin-flow/index.md)
- [油锅](/zh-hans/migrate/kotlin/coil/index.md)
- [AndroidX 介质3](/zh-hans/migrate/kotlin/media3/index.md)
- [AndroidX 导航](/zh-hans/migrate/kotlin/jetpack-navigation/index.md)
- [AndroidX 呼号](/zh-hans/migrate/kotlin/android-paging/index.md)
- [喷气包制片](/zh-hans/migrate/kotlin/jetpack-compose/index.md)
- [会议室](/zh-hans/migrate/kotlin/room/index.md)
- [WorkManager](/zh-hans/migrate/kotlin/workmanager/index.md)
