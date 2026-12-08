# Slint Model / ModelRc → FFCrate (英语).

API 和标准 —— 部分覆盖率

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `ModelRc, VecModel, set_row_data` | 抓图 |
| `for model, ListView` | FlashList 或 VirtualRows 闪存 |

## 移植步骤

将 ModelRc 替换为数据快照,并将行_ 更改为给场景所有者的信件。明确指定行ID并选择 FlashList 或 VirtualRows 。

### 模型、更新和密钥

当您更改模型时通知消费者。 请将编辑状态保留在密钥上, 而不是可更改的索引上 。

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

在编辑第三行后在开头插入该行.

[示例参考](/zh-hans/libraries/hooks/#api)

### 中继器和虚拟化

描述线的高度和获取可见线的方法。将选择与位置分开保存。

`virtual_rows.rs`

```rust
use ffcrate::{Node, hooks::Scope, view};

fn virtual_rows(_cx: &mut Scope<'_>) -> Node {
    let rows: Vec<_> = (1..=40)
        .map(|i| {
            view! {
                <Row padding={6.0} gap={14.0}>
                    <Text text={format!("Entry {i:02}")}/>
                    <Text text={format!("{} items", 300 + i * 8)}/>
                </Row>
            }
        })
        .collect();
    view! { <VirtualRows key={14} height={161.0} row_height={32.0} overscan={3}>{rows}</VirtualRows> }
}
```

**检查修改**

向中间滚动并改变模型的构成.

[示例参考](/zh-hans/components/virtual-rows/)

## 验证结果

检查中间插入/移动的行,滚动后移动和编辑可见的字符串.

## FFCrate 支持的功能

Slint ModelTracker 点事件和延期模型都是手动重写.

[FFCrate 文档](/zh-hans/libraries/layout/) · [主要来源](https://docs.slint.dev/latest/docs/rust/slint/trait.Model)
