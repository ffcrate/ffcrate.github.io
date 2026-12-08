# Kotlin 多平台 → FFCrate

先梳理公共和平台源码集，再移植共享 UI 并保留平台专用服务。

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `@Composable, expect/actual` | 执行的节点和特点 |
| `stateIn, collectAsState, remember` | `use_sync_external_store, use_state` |
| `commonMain, platform modules, Koin` | `Cargo, Services, trait` |
| `ComponentContext, ChildStack` | 导航组件和范围 |
| `SQLDelight, Ktor, serialization` | ffcrate-db, HTTP 端口, DSO |

## 移植步骤

将一个屏幕移动到相同的输入数据。

### 共享的 UI 和平台适配器

Pass a title and an urgent flag. Both rows show the title and add Urgent only when the flag is true.

```kotlin
import androidx.compose.foundation.layout.Row
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable

@Composable
fun OrderRow(title: String, urgent: Boolean) {
    Row {
        Text(title)
        if (urgent) Text("Urgent")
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

### 状态快照和快照

源代码的快照会成为场景的输入。 如果用户界面依赖于初始值, 请保存初始值、 混和和启动规则 。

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

在挂载前和挂载后立即更新该值,并比较最终图片.

[示例参考](/zh-hans/libraries/hooks/#api)

### 模块和区域参考资料

在Rust库中设置一个共同域,在主机中执行,在一个区域装订的服务应该像屏幕或应用程序一样存活.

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

替换一个固定服务,并检查相邻窗口的面积没有改变.

[示例参考](/zh-hans/libraries/hooks/#api)

### 记录的分解和现状

给每个记录自己的密钥,记录存储的值,并在销毁过程中偏转过时的事件.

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

从嵌入的路线返回,然后用恢复的模型重新启动主机.

[示例参考](/zh-hans/libraries/routing/)

### SQL 和运输

保存图案和协议。 明确移动 SQL 设置和 HTTP 错误显示 。 iOS 和 Android 可以使用不同的运输适配器 。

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

检查交易后的API合同测试和值.

19,513 GitHub → 2026-12-04. [指标来源](https://github.com/JetBrains/compose-multiplatform) 编曲多平台恒星.

## 与 FFCrate 的比较

### 共同平台和平台的分离

#### `Kotlin Multiplatform`

Kotlin多平台在常见的Main中保留了通用代码,在单独的源集中保留了平台执行.

[项目文档](https://kotlinlang.org/docs/multiplatform/multiplatform-discover-project.html)

#### FFCrate

FFCrate通过Cargo 包将Rust域模型和主机分离,一个场景在本地和Web组装,系统功能仍然存在于适配器中.

[FFCrate 文档](/zh-hans/guides/project-structure/)

### 系统 UI 表面

#### `Kotlin Multiplatform`

组成多平台提供了通用的申报UI,并与它的平台容器集成.

[项目文档](https://www.jetbrains.com/compose-multiplatform/)

#### FFCrate

FFCrate嵌入式可以逐渐与受控表面连接,所有者传送输入,Rust场景保留元素和模型的身份.

[FFCrate 文档](/zh-hans/api/#ffcrate-brownfield)

## 记录原有行为

删除常见的 Main / 实际矩阵和平台依赖性。 查找 Compose 多平台、 碱基、 网络客户端和可导的 XCF 框架的边界 。

## 移植视图

执行一个常见的 Rust 场景。 需要的话可以链接到移动、 桌面和网络目标。 请在浏览器布局上分别检查 Compose 的布局规则 。

## 数据与宿主

保存您已有的 SQLDelight 数据和 URL。 将您的 KMP 业务逻辑保存在临时本地界面之后, 或迁移一个具有相同合同测试的模块 。

## 比较两个版本

在两个移动主机上运行一个样本,检查计划/交易导出和取消,并检查网络上的CORS和直接链接.

[项目文档](https://kotlinlang.org/docs/multiplatform/multiplatform-discover-project.html)

## 库与工具

- [编写多平台](/zh-hans/migrate/kotlin-multiplatform/compose-multiplatform/index.md)
- [Ktor 客户端](/zh-hans/migrate/kotlin-multiplatform/ktor/index.md)
- [科特林科罗提内斯/流动](/zh-hans/migrate/kotlin-multiplatform/kotlin-flow/index.md)
- [油锅](/zh-hans/migrate/kotlin-multiplatform/coil/index.md)
- [柯因语Name](/zh-hans/migrate/kotlin-multiplatform/koin/index.md)
- [SQLDelight](/zh-hans/migrate/kotlin-multiplatform/sqldelight/index.md)
- [分解](/zh-hans/migrate/kotlin-multiplatform/decompose/index.md)
- [AndroidX 呼号](/zh-hans/migrate/kotlin-multiplatform/android-paging/index.md)
