# 组合 FFCrate

SDK 需要适配器

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `Publisher, sink, AnyCancellable` | 外部图像 |
| `switchToLatest, debounce, receive(on:)` | 操作 ID 和主机命令 |

## 移植步骤

删除发布器/ 订阅器、 调度器和 AnyCancellic 。 将想要的输出转换为信件或存储快照, 从所有者处取消订阅, 保存错误和后压语义 。

### 出版、汇和注销

支持使用寿命周期订阅和错误类型。 当您频繁发布时, 请确定需要哪些 UI 图像 。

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

删除屏幕,并确保关闭后不会出现任何变化.

[示例参考](/zh-hans/libraries/hooks/#api)

### 运算符和流量变化

很明显, 想象一下改变活动源并排队送货线。 UI 拥有者只应用想要的响应 。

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

订阅变更后,提供后期结果.

## 验证结果

重放延迟发送,取消,终止失败的出版商,在场景关闭后发布回应.

## FFCrate 支持的功能

组合以Swift捆绑保存或根据合同重写.

[FFCrate 文档](/zh-hans/libraries/worklets/) · [主要来源](https://developer.apple.com/documentation/combine)
