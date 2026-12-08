# Pinia → FFCrate 单倍径

图书馆 · 可移动

14,776 GitHub星等为2026-12-04. [指标来源](https://github.com/vuejs/pinia).

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `defineStore, state, actions` | 场景状态类型和动作 |
| `getters, storeToRefs, $subscribe` | use_memo 和 use_sync_external_store 双双双双 |

## 移植步骤

将状态/ 动作移动到 Rust 上, 获取器带着干净的特性离开, 并通过订阅共享图片 。 对于组件外的使用Store, 将链接直接或通过 Services 传输到商店 。

### 状况和行动

保存每个商店和明确切换的单独实例 。 补丁通过 enum 消息应用或写入 Rust 字段 。

`typed_state.rs`

```rust
#[derive(Clone, Debug, Default, PartialEq, Eq)]
struct Orders {
    selected: Option<u64>,
}

enum Message {
    Select(u64),
    Leave,
}

fn reduce(state: &mut Orders, message: Message) {
    state.selected = match message {
        Message::Select(id) => Some(id),
        Message::Leave => None,
    };
}
```

**检查修改**

重复所选顺序的更改和重置.

### 用户、订阅和安保部门改革

插入源状态的快照 。 在 SSR 上, 请创建它, 以免用户值分离 。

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

打开两个独立的SSSR会话并升级一个商店.

[示例参考](/zh-hans/libraries/hooks/#api)

## 验证结果

请检查access-date=中的日期值 (帮助) 隐形突变,单字域订阅,范围变化,以及HMR互动.

## FFCrate 支持的功能

插件 Pinia 和 Vue devtools 未执行 。

[FFCrate 文档](/zh-hans/libraries/hooks/) · [主要来源](https://pinia.vuejs.org/introduction.html)
