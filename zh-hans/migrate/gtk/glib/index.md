# GLib / GObject → FFCrate 高压电源

库 需要适配器

1,778 GitHub → GLib 镜像星等,位于2026-12-04. [指标来源](https://github.com/GNOME/glib) 星等.

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `GObject properties, signal, notify` | 已键入图像和存储符号 |
| `MainContext, idle_add, GTask` | 团队和工作间 |

## 移植步骤

将您的信号、 MainContext 和 GSource 计时器传送到所有者的生命周期。 快照您的运气。 描述所有权流和与 FFI 断开的信号 。

### 属性、通知和型号

将 GObject 数据从 GLib 所有权中分离出来。 本地适配器在您需要通知时会传送图片, 清理会断开连接 。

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

请检查access-date=中的日期值 (帮助) 听者初读和删除.

[示例参考](/zh-hans/libraries/hooks/#api)

### 基本周期和背景任务

如果 GLib 循环仍然服务于表面, 则将 GLib 循环保存到旧主机中。 用已撤销的ID 传输大型任务 。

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

在任务期间完成窗口并检查清理.

[示例参考](/zh-hans/libraries/hooks/#api)

## 验证结果

检查 GTask 取消、 计时器删除和关闭后不呼叫 。

## FFCrate 支持的功能

GLib主循环仍保留在GTK主机中. FFCrate依赖于自己的OS循环.

[FFCrate 文档](/zh-hans/libraries/worklets/) · [主要来源](https://docs.gtk.org/glib/)
