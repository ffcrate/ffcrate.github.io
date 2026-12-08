# Java / JVM → FFCrate 单曲

替换一个 Swing 视图，保留模型，并继续让耗时工作离开事件分发线程。

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `Awt EventQueue, Swing JFrame, JavaFX Stage` | 窗口Spec、 场景、 窗口命令 |
| `ActionListener, ObservableValue` | `Action, Model, HookEvent` |
| `TableModel, TableView, RowSorter` | ffcrate-table, 稳定记录 |
| `JDBC, Hibernate, Bean Validation` | 服务端口,ffcrate-db,可核查类型 |
| `SwingWorker, Task<V>, Executor` | 工作、 信件和取消 |

## 移植步骤

将一个屏幕移动到相同的输入数据。

### Windows 、 面板和流

将窗口和嵌入面板分别翻译。不要将 EDT 或 FX 应用程序线索调用转到 Rust 计算中 。

`desktop.rs`

```rust
use ffcrate::{GlobalId, Node, WindowSpec, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let presented = use_state(|| false);
    let toggle = on_press(|e| presented.update(e, |value| !value));
    let spec = WindowSpec::new("Project inspector", "inspector", 520, 370).custom_chrome(true);

    let window = if *presented.get() {
        view! {
            <Dialog id={GlobalId::new(36)} title={spec.title} on_dismiss={toggle}>
                <Text text={format!("{} × {} · /{}", spec.width, spec.height, spec.route)}/>
            </Dialog>
        }
    } else {
        view! { <Spacer/> }
    };
    view! {
        <Column gap={9.0}>
            <Text text="Secondary window route: inspector" wrap={true}/>
            <Button key={toggle} action={toggle} label="Show window"/>
            {window}
        </Column>
    }
}
```

**检查修改**

打开第二个窗口,通过窗口ID检查动作的路由.

[示例参考](/zh-hans/libraries/desktop/)

### 收听者、 JavaBeans 和属性

Render the current count, increment with Add and return to zero with Reset. The actions mutate the count owned by this screen.

```java
import javax.swing.*;

final class Counter extends JPanel {
    private int count;

    Counter() {
        setLayout(new BoxLayout(this, BoxLayout.Y_AXIS));
        var status = new JLabel("Count 0");
        var increment = new JButton("Add");
        var reset = new JButton("Reset");
        increment.addActionListener(event -> status.setText("Count " + ++count));
        reset.addActionListener(event -> {
            count = 0;
            status.setText("Count 0");
        });
        add(status);
        add(increment);
        add(reset);
    }
}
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

### 表格模型和选择

移动列类型和排序以标记。当字符串索引在过滤时发生变化时,按记录ID存储选择。

`table.rs`

```rust
use ffcrate::{Node, Track, component, hooks::Scope, view};
use ffcrate_table::{Column, Date, DateRange, Table};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let single_day = use_state(|| false);
    let filter = on_press(|e| single_day.update(e, |value| !value));
    let at = |day| Date::new(2026, 11, day).unwrap();
    let rows = [(1_u64, at(20), 880_u32), (2, at(21), 720), (3, at(22), 946)];
    type Row = (u64, Date, u32);
    let columns = |project: fn(&Row) -> Node, output: fn(&Row) -> Node| {
        [
            Column::new("project", "Project", Track::Pixels(90.0), project),
            Column::new("total", "Completed", Track::Fr(1.0), output),
        ]
    };
    let end = if *single_day.get() {
        "2026-11-20"
    } else {
        "2026-11-22"
    };
    let range = DateRange::parse("2026-11-20", end).unwrap();
    let count = rows.iter().filter(|row| range.contains(row.1)).count();
    let caption = format!("Entries in period: {count}");

    let columns = columns(
        |row| view! { <Text text={format!("№{}", row.0)}/> },
        |row| view! { <Text text={format!("{} items", row.2)}/> },
    );
    view! {
        <Column gap={8.0}>
            <Text text={caption}/>
            <Button key={filter} action={filter} label="One day / three days"/>
            <Table key={25} label="Projects" columns={&columns} rows={&rows} row_id={|row| row.0}
                   period={(range, |row| row.1)} height={140.0}/>
        </Column>
    }
}
```

**检查修改**

排序并过滤表格,然后执行关于所选命令的命令.

[示例参考](/zh-hans/libraries/table/)

### JVM 代码、 SQL 和验证

将 JVM 服务保存到它服务其他应用程序的合同中。 将本地交易请求传输到第一个 Rust 适配器 。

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

检查交易失败,重复,以及以引号为参数的字符串.

### 长期业务

将消息传送到任务密钥。 通过进度事件更新 UI 流中的树 。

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

运行操作,确保UI仍然可用,然后取消.

[示例参考](/zh-hans/libraries/hooks/#api)

23,605 GitHub → OpenJDK 星等为2026-12-04. [指标来源](https://github.com/openjdk/jdk)

## 与 FFCrate 的比较

### 版式和事件

#### `Java / JVM`

摇摆与布局管理器组装面板,动作和更新与AWT事件管理器绑定.

[项目文档](https://docs.oracle.com/javase/tutorial/uiswing/concurrency/dispatch.html)

#### FFCrate

FFCrate允许您通过Scene::update明确模拟动作,并从共享的Rust节点组装一个布局,屏幕可以在Testkit中检查而无需运行JVM.

[FFCrate 文档](/zh-hans/libraries/core/)

### 窗口和网络试点

#### `Java / JVM`

JavaFX组合变为场景图,并创建独立的Stage窗口.

[项目文档](https://openjfx.io/openjfx-docs/)

#### FFCrate

FFCrate采用单一输入,窗口管理和UI模式,表格屏幕可以使用之前的JVM服务器在网络上进行试运行,并单独本土打开.

[FFCrate 文档](/zh-hans/libraries/desktop/)

## 记录原有行为

将UI类从DAO类中分离出来,背景任务,以及商业规则. Mark EDT/JavaFX 应用程序线索,JNI,表格专用模型,以及DAO交易.

## 移植视图

将 Spring 或 JVM 服务留在旧的 API 后面。 对于 UI, 用 Scene/ Node 替换面板和收听器, TableModel 替换有稳定标识符的字符串和 ffcrate-table 。

## 数据与宿主

通过明确合同移动 JDBC, 排序和文件。 对于 Android , 请将 intent 消费 保留给活动 。 对于 Linux 上的 Swing 飞行员, 请使用浏览器主机或保存当前本地容器 。

## 比较两个版本

比较字符串导出,本地化排序,模仿一个长的DAO,并在不支持的环境中完成一个应用程序.

[项目文档](https://docs.oracle.com/javase/tutorial/uiswing/)

## 库与工具

- [JUnit](/zh-hans/migrate/java/junit/index.md)
- [休眠ORM( 休眠ORM)](/zh-hans/migrate/java/hibernate/index.md)
- [JavaFX / OpenJFX 软件](/zh-hans/migrate/java/javafx/index.md)
- [杰克逊](/zh-hans/migrate/java/jackson/index.md)
- [JDBC](/zh-hans/migrate/java/jdbc/index.md)
- [会议室](/zh-hans/migrate/java/room/index.md)
- [挥动/自动控制](/zh-hans/migrate/java/swing/index.md)
- [WorkManager](/zh-hans/migrate/java/workmanager/index.md)
