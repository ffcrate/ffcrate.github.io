# 反应原生 MMKV → FFCrate

· 部分报道

8,534 GitHub星等为2026-12-04. [指标来源](https://github.com/margelo/react-native-mmkv).

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `MMKV getAllKeys, getString, delete` | 版本导出和存储 |
| `useMMKVString, addOnValueChangedListener` | 存储和use_sync_external_store |

## 移植步骤

在当前版本中,卸下一组中性版本的密钥和值。在临时存储器中打开,并在检查后以解剖方式发布,并将这些秘密转移至ffcrate-secrets 。

### 密钥格式和迁移

通过工作 MMKV 导出密钥。 保存类型、 Unicode 值和版本, 并在发布前重新读取 。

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

中断后尝试重复,并确保旧数据仍可读.

### 同时阅读和听众

读取初始镜头, 然后在成功录制后发送通知。 通过安全适配器单独卸载这些秘密 。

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

从另一个屏幕更改值, 并确保图片更新.

[示例参考](/zh-hans/libraries/hooks/#api)

## 验证结果

检查中断后的再进口,类型,Unicode值,没有诊断性秘密.

## FFCrate 支持的功能

FFCrate存储支持在本地主机上进行mmap. MMKV二进制格式不兼容.

[FFCrate 文档](/zh-hans/libraries/storage-options/) · [主要来源](https://github.com/margelo/react-native-mmkv)
