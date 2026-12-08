# 科特林科罗提内斯/流 → FFCrate

库 需要适配器

13,822 GitHub 星等为2026-12-04. [指标来源](https://github.com/Kotlin/kotlinx.coroutines).

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `StateFlow, SharedFlow, collectAsState` | use_sync_external_store 和 Store 信号 |
| `flatMapLatest, combine, debounce` | 生成 ID、 快照、 工作表 |

## 移植步骤

拆卸状态Flow/SharedFlow和缓冲器, 在哪里取消和 coroutine 范围处理。 将状态作为快照给订阅者, 在 Worklet 或主机服务中运行长期操作 。

### 州花和县花

确定流是否有当前值或仅仅是事件。您离开时创建初始快照并取消订阅。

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

在第一次排放前后检查您的订阅。

[示例参考](/zh-hans/libraries/hooks/#api)

### 转换和取消

而不是自动切换源,而是指定活动 ID。使用自有数据和个人结果事件来计算 。

`query_result.rs`

```rust
#[derive(Default)]
struct Query<T> {
    active: u64,
    result: Option<Result<T, String>>,
}

impl<T> Query<T> {
    fn start(&mut self) -> u64 {
        self.active += 1;
        self.active
    }

    fn finish(&mut self, ticket: u64, result: Result<T, String>) -> bool {
        if self.active != ticket {
            return false;
        }
        self.result = Some(result);
        true
    }
}
```

**检查修改**

即使在取消运输错误的情况下也丢弃前一个结果.

## 验证结果

请检查access-date=中的日期值 (帮助) 连接、信号重播、护理取消和UI错误发送。

## FFCrate 支持的功能

选择调度器、反压和结构取消是适配器的责任。

[FFCrate 文档](/zh-hans/libraries/worklets/) · [主要来源](https://kotlinlang.org/docs/flow.html)
