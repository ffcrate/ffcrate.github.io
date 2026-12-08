# 社区工具. Mvvm / Maui → FFCrate

库 需要适配器

3,777 GitHub ^ 社区Toollkit. Mvvm 星等 2026-12-04. [指标来源](https://github.com/CommunityToolkit/dotnet)

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `ObservableObject, RelayCommand` | 已键入并启用 |
| `WeakReferenceMessenger, ObservableValidator` | 图片、范围和明确清洁 |

## 移植步骤

创建 RelayCommand 、 可观察财产、 信使、 行为和平台扩展。 将命令移动到 Action , 属性输入状态, 并订阅干净的钩子 。

### 可观察对象和团队

将生成的设置器表达为 Rust, CanExecute 从模型中显示。 调用动作ID命令 。

`reducer.rs`

```rust
use ffcrate::{Action, ActionKind, Model, Node, Scene, View, WindowCommand, view};

const ADD: u64 = 10;
const RESET: u64 = 11;
struct Counter;

impl Scene for Counter {
    fn view(&self, model: &Model, _: &View) -> Node {
        let count = model.get("count").parse::<u32>().unwrap_or_default();
        view! {
            <View class="p-6 gap-4 bg-canvas">
                <Text class="text-2xl text-primary" text={format!("Count {count}")} />
                <Button action={ADD} label="Add" />
                <Button action={RESET} label="Reset" />
            </View>
        }
    }

    fn update(&self, model: &mut Model, action: &Action, _: &mut Vec<WindowCommand>) {
        let current = model.get("count").parse::<u32>().unwrap_or_default();
        let next = match (action.kind, action.id) {
            (ActionKind::Press, ADD) => current.saturating_add(1),
            (ActionKind::Press, RESET) => 0,
            _ => return,
        };
        model.set("count", next.to_string());
    }
}
```

**检查修改**

检查更改前后的动作.

### 信使、鉴定和设计

淡化总线事件并坚持快照。 将窗体错误放在字段旁边, 编辑时重置 。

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

关闭事件接收方并重复发布.

[示例参考](/zh-hans/libraries/hooks/#api)

## 验证结果

检查 CanExecute, 取消ASync 命令, 生命周期订阅, 并保存转换后的焦点 。

## FFCrate 支持的功能

生成器和XAML行为工具包不运行在Rust内部.

[FFCrate 文档](/zh-hans/libraries/hooks/) · [主要来源](https://learn.microsoft.com/en-us/dotnet/communitytoolkit/)
