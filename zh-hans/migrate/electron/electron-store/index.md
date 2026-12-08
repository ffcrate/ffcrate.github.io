# 电子存储 FFCrate

· 部分报道

5,032 GitHub星等为2026-12-04. [指标来源](https://github.com/sindresorhus/electron-store).

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `schema, defaults, migrations` | 储存和核查 |
| `onDidChange, watch, clear` | 闪光弹 |

## 移植步骤

描述计划/ 默认和用户数据路径。 复制旧的快照, 用版本导入条目, 并将秘密放入系统存储 。

### 文件、 计划和默认

匹配当前图和缺失/ 默认。 仅在读取和检查后才能启用新版本 。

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

下载一个带有空的和缺失的字段的旧文件.

### 多个窗口中的设置

为所有实例发布单一的设置源。 将重设操作写成单独的动作 。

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

重置一个窗口中的设置并检查另一个窗口.

[示例参考](/zh-hans/libraries/hooks/#api)

## 验证结果

检查中断进入后进口,递增迁移,以及双窗口流通.

## FFCrate 支持的功能

电子存储格式和onDidChange机制与FFCrate Store不同.

[FFCrate 文档](/zh-hans/libraries/storage-options/) · [主要来源](https://github.com/sindresorhus/electron-store)
