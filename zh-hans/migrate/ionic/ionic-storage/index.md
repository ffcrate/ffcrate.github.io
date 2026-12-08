# @ionic/ storage ^ FFCrate (英语).

· 部分报道

456 GitHub星等为2026-12-04. [指标来源](https://github.com/ionic-team/ionic-storage) 星等为1等.

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `Ionic Storage create, drivers, keys` | 版本导出和存储 |
| `get, set, remove, ready` | 快照和存储可用性 |

## 移植步骤

保存命名空间、 密钥计划, 并明确导出现有应用程序的数据 。 将本地数据库、 首选项和秘密分开, 并将浏览器的存储与来源链接 。

### 驱动器、价值类型和迁移

识别您选择的实际驱动程序。 保存缺失密钥的类型和规则, 直到写入新图层 。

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

从 SQLite 和浏览器驱动器中导出一个条目并进行比较.

### 监测和恢复

制作初始启动状态, 并在录制完成后通知 UI 。 淡化运行时间缓存和长效状态 。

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

无网络运行并在重启后恢复状态.

[示例参考](/zh-hans/libraries/hooks/#api)

## 验证结果

使用用户数据检查更新,重复导入,以及不同的平台驱动程序.

## FFCrate 支持的功能

旧驱动器的二进制格式取决于平台。 在切换前检查数据副本 。

[FFCrate 文档](/zh-hans/libraries/storage-options/) · [主要来源](https://github.com/ionic-team/ionic-storage)
