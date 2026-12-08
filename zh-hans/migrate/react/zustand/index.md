# Zustand — FFCrate (英语:FDOC0X) 维基百科中的相关条目: 维基百科中的相关条目: 维基语录链接:名人名言 - 分类

图书馆 · 可移动

59,165 GitHub星等为2026-12-04. [指标来源](https://github.com/pmndrs/zustand).

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `create, vanilla store, subscribe` | `use_sync_external_store, StoreSignal` |
| `useStore(selector), shallow, persist` | use_memo 和版本状态 |

## 移植步骤

升起一个带有打字状态的 Rust - store。 通过 use_sync_external_store 将选中的不可变的图像返回订阅者, 并坚持一个版本格式 。

### 创建商店、 设置和订阅

订阅并清晰阅读图片,存储模式可以保持为独立的Rust类型.

**Исходная интеграция**

```tsx
import { create } from "zustand";

const useRevision = create<{ value: number; refresh: () => void }>(
  set => ({ value: 0, refresh: () => set(state => ({ value: state.value + 1 })) }),
);
export function Revision() {
  const { value, refresh } = useRevision();
  return <button onClick={refresh}>Revision {value}</button>;
}
```

**API FFCrate для переноса**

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

组件外的更新应到达订阅者,而不重新创建屏幕.

[示例参考](/zh-hans/libraries/hooks/#api)

### 选择者和坚持

通过输入保存衍生工具。 要坚持, 在打开新应用程序前移动密钥、 版本和字段选择 。

`versioned_import.rs`

```rust
use std::collections::BTreeMap;

#[derive(Default, Debug, PartialEq, Eq)]
struct Preferences {
    compact: bool,
    limit: u32,
}

fn read_export(fields: &BTreeMap<String, String>) -> Result<Preferences, &'static str> {
    if fields.get("version").map(String::as_str) != Some("1") {
        return Err("unsupported export version");
    }
    Ok(Preferences {
        compact: fields
            .get("compact")
            .ok_or("missing compact")?
            .parse()
            .map_err(|_| "invalid compact flag")?,
        limit: fields
            .get("limit")
            .ok_or("missing limit")?
            .parse()
            .map_err(|_| "invalid page limit")?,
    })
}
```

**检查修改**

检查部分镜头和不兼容版本的金库.

## 验证结果

改变两个独立字段,确保第二消费者在第一时不更新.

## FFCrate 支持的功能

序列化方案,中间软件和时间来源由应用程序决定.

[FFCrate 文档](/zh-hans/libraries/hooks/#api) · [主要来源](https://zustand.docs.pmnd.rs/)
