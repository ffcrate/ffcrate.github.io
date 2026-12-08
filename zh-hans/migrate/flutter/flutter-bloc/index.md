# Bloc / flutter_bloc → FFCrate 单曲

图书馆 · 可移动

12,496 GitHub星等为2026-12-04. [指标来源](https://github.com/felangel/bloc).

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `Bloc, Cubit, emit` | 减少场景和信件类型 |
| `BlocBuilder, BlocListener, buildWhen` | 图片来自商店、范围、use_effect |

## 移植步骤

保留明显的事件和过渡到现在. BlocBuilder 替换为订阅快照, BlocListener 替换为清理效果,寄存器替换为打字服务.

### 事件、状态和发射

比较状态和事件,保持其处理顺序,从干净的部分写入命令和网络效果.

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

运行相同的消息历史并比较结果.

### 企业建设、消费者和副作用

屏幕读取图片、导航动作和小吃栏执行单独的命令。使用所需的投影来限制更新。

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

新图像更新了UI,而不重排旧命令.

[示例参考](/zh-hans/libraries/hooks/#api)

## 验证结果

比较两个事件比赛和屏幕关闭时的状态序列.

## FFCrate 支持的功能

附录中必须界定按事件类型和解除的优先顺序。

[FFCrate 文档](/zh-hans/libraries/core/) · [主要来源](https://bloclibrary.dev/)
