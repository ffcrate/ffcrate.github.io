# 反应UI → FFCrate

库 需要适配器

8,558 GitHub 星等为2026-12-04. [指标来源](https://github.com/reactiveui/ReactiveUI).

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `ReactiveObject, WhenAnyValue` | use_sync_external_store 和备忘录 |
| `ReactiveCommand, WhenActivated, Dispose` | 场景动作、 use_effect 和清理 |

## 移植步骤

将 ReactiveCommand, WhenAnyValue 和激活范围与状态和订阅进行对比。单独收集还原器、自定义副作用和错误处理。

### 反应状态和选择器

根据期望的变化更新模型的不可变图,限制与期望字段的预测的比较.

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

行中有两个更改应该给出最后一幅图片.

[示例参考](/zh-hans/libraries/hooks/#api)

### 反应命令和激活

传输命令可用性以启用计算。 关闭激活区订阅以清理 。

`use_effect.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn editor(cx: &mut Scope<'_>) -> Node {
    let field = use_element_ref();
    use_effect((), move |commands| {
        field.focus(commands);
        None
    });
    view! { <Input reference={field} placeholder="Draft" /> }
}
```

**检查修改**

重新激活屏幕并检查一个订阅.

[示例参考](/zh-hans/libraries/hooks/#api)

## 验证结果

检查注意时的取消命令, 重放属性, 焦点和延迟排放后的错误 。

## FFCrate 支持的功能

Rx排程器和反应UI计算链在特定情景的边缘复制.

[FFCrate 文档](/zh-hans/libraries/hooks/) · [主要来源](https://www.reactiveui.net/docs/)
