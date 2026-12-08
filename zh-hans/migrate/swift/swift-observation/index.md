# 快速观测 FFCrate

API 和标准可以移动

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `@Observable, @State, withObservationTracking` | 状态和范围,按照片计算 |
| `Observation callbacks, @Bindable` | `StoreSignal, use_sync_external_store` |

## 移植步骤

收集一个状态的不可改变的快照。 对于绑定, 请写入动作, 而不是共享可修改的链接。 对于树外的观察, use_sync_external_store 。

### 型号、状态和阅读

从您所观察的对象中取出变量输入,选择一个实例就足够了.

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

检查两个独立对象的更改.

[示例参考](/zh-hans/libraries/hooks/#api)

### 与现有模式的关系

虽然Swift源被保存,但在更改后发布一个打入的图像,在边界上维护和清除订阅.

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

将模型切换到屏幕外,并确保更新.

[示例参考](/zh-hans/libraries/hooks/#api)

## 验证结果

替换对象后重新启动屏幕,比较单个订阅者的更新和值的新鲜度.

## FFCrate 支持的功能

在 Rust 中没有从 @Observatory 自动读取跟踪 。

[FFCrate 文档](/zh-hans/libraries/hooks/) · [主要来源](https://developer.apple.com/documentation/observation)
