# Redux 工具箱 / RTK 查询 → FFCrate

· 部分报道

11,249颗GitHub恒星,位于2026-12-04. [指标来源](https://github.com/reduxjs/redux-toolkit) 星等为1,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,3,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `createSlice, createReducer, dispatch` | enum 信件, 净减少 |
| `Provider, useSelector, createApi` | 背景 use_memo 数据端口 |

## 移植步骤

用 Rust 枚举表示操作和负载，用函数表示 reducer。保留 selector 和中间件顺序。单独移植 RTK Query 的标签失效和变更回滚。

### 切片、行动和减少

保存动作的语义。 Immer 补丁被替换为在减速器或状态副本中修改 Rust 字段 。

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

Play Setlect and Leave on the same introduction. 福尔摩斯游戏公司(英语:FRDOC0X Play Setlect and Leave)在相同的输入上运行和离开.

### 提供者、选择者和RTK 查询

源快照成为选择器的输入. Refetch,缓存标记和中间软件RTK Query在数据适配器中分别拆解.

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

提交当前选择器的动作和检查,在离开时重排和取消.

[示例参考](/zh-hans/libraries/hooks/#api)

## 验证结果

重现所记录的动作序列和服务器失败时乐观突变的结果.

## FFCrate 支持的功能

FFCrate给出一个模型,订阅,中件Redux和规范服务器缓存由应用程序执行.

[FFCrate 文档](/zh-hans/libraries/hooks/) · [主要来源](https://redux.js.org/toolkit/rtk-query/overview)
