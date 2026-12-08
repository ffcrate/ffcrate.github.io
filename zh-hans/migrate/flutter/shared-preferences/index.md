# 共享_ 首选项_ FFCrate

· 部分报道

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `getString, getBool, setInt` | 存储和版本密钥 |
| `reload, SharedPreferencesAsync` | 签名 |

## 移植步骤

在过渡版中卸载密钥和类型。 导入到一个键入的 Store 并存储迁移版本。 密钥和大数据来自首选项 。

### 密钥和类型

写下默认和密钥类型。 读取旧数据时, 密钥的存在及其假/ 0 状态不同 。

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

检查没有密钥的新配置文件,并用假/0更新.

### 图像的一致性

对于多个所有者,在录制后同步读取。给观察者一个版本的镜头 。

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

从不同的窗口更新设置并检查两个场景.

[示例参考](/zh-hans/libraries/hooks/#api)

## 验证结果

请检查date=中的日期值 (帮助) 文件的旧版本,默认值,事故后并行访问和再导入.

## FFCrate 支持的功能

平台首选项的一般格式与Story不直接兼容.

[FFCrate 文档](/zh-hans/libraries/storage-options/) · [主要来源](https://pub.dev/packages/shared_preferences)
