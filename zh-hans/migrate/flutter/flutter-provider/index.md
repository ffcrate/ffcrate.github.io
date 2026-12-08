# 提供方/更改通知方 FFCrate

图书馆 · 可移动

5,248颗GitHub恒星在2026-12-04. [指标来源](https://github.com/rrousselGit/provider) 恒星在2026-12-04.

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `Provider, MultiProvider, context.read` | 服务和背景 |
| `ChangeNotifier, notifyListeners, Selector` | `StoreSignal, use_sync_external_store` |

## 移植步骤

选择数据的所有者和每个提供者的寿命。通过服务传输服务,通过快照传输数据以及use_sync_external_store,将计算出的数值放入清洁选择器中。

### 依附关系和继承

转移其生活的依附关系和领域。改变树的含义,通过上下文或外部图像来查看。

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

替换一个在面团树下提供商.

[示例参考](/zh-hans/libraries/hooks/#api)

### 通知人和消费者

在通知和退出生命周期前准备一个不可改变的镜头。选择器传输想要的字段的投影。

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

更新阶段外的值并删除消费者.

[示例参考](/zh-hans/libraries/hooks/#api)

## 验证结果

选中可创建一个想要的范畴的实例, 两个独立订阅, 关闭后清除收听者 。

## FFCrate 支持的功能

继承重建的Flustter的语义不同:保持期望的行为并测量更新.

[FFCrate 文档](/zh-hans/libraries/hooks/) · [主要来源](https://pub.dev/packages/provider)
