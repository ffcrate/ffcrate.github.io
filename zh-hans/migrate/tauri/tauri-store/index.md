# Tauri 商店 FFCrate

· 部分报道

337,515 npm ^ @tauri-apps/plugin-store下载2026-11-26 – 2026-12-02. [指标来源](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/@tauri-apps/plugin-store) 互联网档案馆的存檔,存档日期2014-09-02.

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `Store.deserialize, LazyStore, entries` | 可测试 |
| `onKeyChange, set, save` | `StoreSignal, use_sync_external_store` |

## 移植步骤

在方案版本下导出以前的 JSON Store。 匹配值和懒惰/ 默认行为, 用原子标记导入到 ffcrate-storage 。

### 存储数据和中性出口

保存密钥及其类型,在单个副本中计数导出,将机密排除在普通集之外.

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

检查未知版本并保存 Unicode.

### 订阅和记录设置

将修改应用到存储器后公布图像。 关闭时取消对实例的用户界面订阅 。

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

从第二个窗口更改设置.

[示例参考](/zh-hans/libraries/hooks/#api)

## 验证结果

请检查access-date=中的日期值 (帮助) 第一次无文件运行,中断时重新运行,并保存旧副本.

## FFCrate 支持的功能

原生 Store FFCrate 不自动读取JSON插件.

[FFCrate 文档](/zh-hans/libraries/storage-options/) · [主要来源](https://v2.tauri.app/plugin/store/)
