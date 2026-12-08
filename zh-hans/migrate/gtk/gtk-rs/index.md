# gtk-rs — FFCrate (英语:FDOC0X) 互联网档案馆的存檔,存档日期2013-09-05.

库 需要适配器

2,360 GitHub 恒星,位于2026-12-04. [指标来源](https://github.com/gtk-rs/gtk4-rs) 星等为1等.

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `gtk4::Widget, gio::ListModel, composite template` | 节点、视图和舞台 |
| `glib::clone!, connect_*, MainContext` | use_effect, Store 信号和主机 |

## 移植步骤

保存 Rust 数据模型并突出显示 GTK 绑定. 传送一个屏幕,带有布局,手势和订阅到 Scene,并通过接口传送 GTK 系统动作.

### GTK 和 Rust - 视图

该域的核心可以在Rust中重新使用. 从Rust结构中分离gtk4对象,并从数据中构建一个新的UI.

`composition.rs`

```rust
use ffcrate::{Node, view};

fn order_row(title: &str, urgent: bool) -> Node {
    view! {
        <Row class="items-center gap-2">
            <Text text={title}/>
            {if urgent { <Text text="Urgent"/> }}
        </Row>
    }
}
```

**检查修改**

单定式给出相同的密钥和行文字.

### Rc、glib::clone 和订阅

不要将 GTK 指针转移到树上。 使用快照和Rust 主机边框的信号, 关闭时删除连接 。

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

关闭后更改原型号, 检查是否没有呼叫.

[示例参考](/zh-hans/libraries/hooks/#api)

## 验证结果

检查焦点顺序, 拖放, 关闭对话框, 返回后更新数据 。

## FFCrate 支持的功能

对于本地 Linux, 使用已有的试运行主机。 浏览器和支持本地主机可以从共享场景组装 。

[FFCrate 文档](/zh-hans/libraries/core/) · [主要来源](https://gtk-rs.org/gtk4-rs/stable/latest/docs/gtk4/)
