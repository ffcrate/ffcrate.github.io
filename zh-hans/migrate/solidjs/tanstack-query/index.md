# TanStack 查询 — FFCrate

· 部分报道

50,805 GitHub 恒星,位于2026-12-04. [指标来源](https://github.com/TanStack/query) 星等为50.

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `queryKey, queryFn, enabled` | 键入并请求 ID |
| `staleTime, gcTime, initialData` | 预算现金和新鲜度政策 |
| `useMutation, onMutate, invalidateQueries` | 动作、 回滚快照、 地址刷新 |
| `QueryClientProvider, HydrationBoundary` | Store 信号、 订阅、 服务器图像 |

## 移植步骤

保留查询键和数据过期规则，明确区分请求等待和失败状态，并决定哪些变更可以在离线时排队。

### 请求的关键和执行

The view consumes one pending, failed or ready result for the active order. Keep query keys, freshness and cancellation in the caller.

```tsx
import type { UseQueryResult } from "@tanstack/react-query";

export function Order({ result }: { result: UseQueryResult<{ title: string }> }) {
  if (result.isPending) return <p>Loading order…</p>;
  if (result.isError) return <p>{result.error.message}</p>;
  return <h1>{result.data.title}</h1>;
}
```

`order_result.rs`

```rust
use ffcrate::{Node, view};

fn order(result: Option<Result<&str, &str>>) -> Node {
    match result {
        None => view! { <Text text="Loading order…"/> },
        Some(Err(message)) => view! { <Text text={message}/> },
        Some(Ok(title)) => view! { <Heading level={1} text={title}/> },
    }
}
```

**检查修改**

Feed the same pending, failed and ready results to both views and compare their text.

### 现金、滞期和GC

将 TTL 和存储时间分开设置 。 内存缓存会限制内存。 时间戳、 背景更新和调试会执行 。

`memory_cache.rs`

```rust
#[cfg(feature = "cache")]
use ffcrate::cache::{Limits, MemoryCache};

#[cfg(feature = "cache")]
fn thumbnail(
    cache: &mut MemoryCache<Vec<u8>>,
    key: &str,
    load: impl FnOnce() -> Vec<u8>,
) -> Vec<u8> {
    if let Some(bytes) = cache.get(key) {
        return bytes.clone();
    }
    let bytes = load();
    let _ = cache.insert(key.to_owned(), bytes.clone(), bytes.len() as u64);
    bytes
}

#[cfg(feature = "cache")]
fn thumbnails() -> MemoryCache<Vec<u8>> {
    MemoryCache::new(Limits {
        max_total_bytes: Some(32 * 1024 * 1024),
        ..Limits::default()
    })
}
```

**检查修改**

模拟新录制,腐烂和在限值上迁移.

### 变异和残疾

描述乐观的补丁、其备份和受影响的密钥。在服务器上使用序列或偶当性进行平行更改。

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

在乐观更新期间返回409,并比较清单恢复情况.

### 订阅和第一张照片

将视图连接到单个密钥截图, 服务器只提前填充安全数据 。 返回时使用主机事件刷新 。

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

SSR和第一个客户结果相同,在出发时订阅被删除.

[示例参考](/zh-hans/libraries/hooks/#api)

## 验证结果

打开使用同一个查询的两个组件，检查请求复用、取消和重新订阅。提交变更时断网，检查重试或回滚。

## FFCrate 支持的功能

FFCrate 提供资源缓存和网络状态。应用负责查询去重、失效、重试和乐观更新回滚。

[FFCrate 文档](/zh-hans/api/#ffcrate-cache) · [主要来源](https://tanstack.com/query/latest/docs/framework/react/overview)
