# RxJS → FFCrate (英语).

库 需要适配器

31,727 GitHub 星等为2026-12-04. [指标来源](https://github.com/ReactiveX/rxjs)

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `Observable, BehaviorSubject, unsubscribe` | `use_sync_external_store, StoreSignal` |
| `switchMap, combineLatest, debounceTime` | 查询 ID、 干净的函数、 计时器 |

## 移植步骤

将每个管道的行为作为合同转移。 指定切换Map为取消前一个任务, 将 concatMap 作为队列, 将共享重播作为一生的快照, 发送已输入的事件 。

### 抓图和清除订阅

将适配器放在流和快照之间,只发布可以改变界面的值,不订阅生命周期订阅.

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

在第一次事件后签名, 请检查初始值和取消.

[示例参考](/zh-hans/libraries/hooks/#api)

### 合并和过时的答案

移动取消和源切换条件。输入聚变和响应过滤应该是单独的功能。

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

File 2 请求和1 延迟结果.

## 验证结果

比较答案种族,取消,反压和单一源错误时的痕量.

## FFCrate 支持的功能

通用可观测库和RxJS调度器在FFCrate中不可用.

[FFCrate 文档](/zh-hans/libraries/worklets/) · [主要来源](https://rxjs.dev/guide/overview)
