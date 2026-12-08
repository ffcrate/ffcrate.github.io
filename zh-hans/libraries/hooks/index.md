# Hook

在场景里保存组件状态、运行 Effect、读取上下文并订阅外部存储。

平台 — macOS → Windows → Web.

`ComponentScene` 和 `Scope` 通过窗口、组件键和槽名定位状态。依赖变化时，`use_memo` 重新计算。

Effect 在提交后执行。为 `use_sync_external_store` 提供 SSR 快照，以及组件挂载后使用的订阅函数。

## 快速开始

macOS 或 Windows · 从根存储

```sh
cargo run --locked --offline -p ffcrate --example counter
```

在 Hooks 历史中，您还可以检查背景、强制性链接和外部存储。

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let items = use_state(|| 120_u32);
    let add = on_press(|e| items.update(e, |n| n.saturating_add(40)));
    let total = *items.get();
    let groups = use_memo(total, || total / 40);
    let status = format!("{total} items · {groups} groups");

    view! {
        <Column gap={10.0}>
            <Text text={status}/>
            <Button key={add} action={add} label="Add 40 items"/>
        </Column>
    }
}
```

## 使用量

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let items = use_state(|| 120_u32);
    let add = on_press(|e| items.update(e, |n| n.saturating_add(40)));
    let total = *items.get();
    let groups = use_memo(total, || total / 40);
    let status = format!("{total} items · {groups} groups");

    view! { <Button key={add} action={add} label={status}/> }
}
```

## Hook 参考

在 `#[component]` 中优先使用简写。在顶层用 `let name = hook(...)` 绑定值和操作，变量名即为键。将 `use_effect`、`use_imperative_handle` 和 `use_debug_value` 写成顶层语句。每个副作用和命令式句柄在调用处有独立的槽位。在普通辅助函数中、循环里需要稳定的条目键时，或键需要在重命名后保留或由多个调用方共享时，使用 `cx` 的具名方法。用 `ComponentScene::new(1, component)` 挂载根组件。

### 状态与计算值

#### `use_state`

为当前组件实例保存计数或草稿等值。

提供初始化器，用 `get` 读取值。在事件中用 `update` 基于最新的存储值进行更新。

```rust
use ffcrate::{Node, component, view};

#[component]
fn counter() -> Node {
    let count = use_state(|| 0_u32);
    let add = on_press(|event| {
        count.update(event, |value| value.saturating_add(1));
    });
    view! { <Button action={add} label={format!("Count {}", count.get())} /> }
}
```

重命名已有状态的变量时，保留原来的槽位键。

```rust
let filter = cx.use_state("query", String::new);
```

[Rustdoc 中的签名](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_state)

#### `use_derived`

计算本次渲染需要的值，例如购物车总金额。

每次求值组件时都会运行闭包。适合无需缓存结果的纯计算。

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn total(cx: &mut Scope<'_>) -> Node {
    let quantity = use_state(|| 3_u32);
    let total_cents = use_derived(|| *quantity.get() * 499);
    let total = format!("${}.{:02}", total_cents / 100, total_cents % 100);
    view! { <Text text={total} /> }
}
```

[Rustdoc 中的签名](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_derived)

#### `use_memo`

在输入不变时复用开销较大的计算结果，例如筛选后的列表。

把所有可能变化的输入作为依赖项传入。依赖项用 `PartialEq` 比较。对于搜索，传入查询和记录版本。

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn search(cx: &mut Scope<'_>) -> Node {
    let query = use_state(String::new);
    let change = on(ActionKind::Change, |event| {
        query.set(event, event.action.value.clone());
    });
    let input = query.get().clone();
    let matches = use_memo(input.clone(), || {
        let needle = input.trim().to_lowercase();
        ["Atlas", "Notebook", "Wayfinder"]
            .into_iter()
            .filter(|item| item.to_lowercase().contains(&needle))
            .collect::<Vec<_>>()
    });
    view! {
        <View class="gap-2">
            <Field action={change} label="Search projects" value={input} />
            <Text text={matches.join(", ")} />
        </View>
    }
}
```

如果辅助函数在同一作用域缓存多条记录的预览，请为每次计算指定独立的键。

```rust
let preview = cx.use_memo(&format!("preview-{id}"), revision, build_preview);
```

[Rustdoc 中的签名](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_memo)

### 副作用与调试

#### `use_effect`

组件挂载后建立外部订阅或发送窗口命令。

副作用在提交后运行，依赖项改变时再次运行。传入 `()` 可将它绑定到挂载周期。返回清理函数，以便在重新运行前和卸载时取消订阅。SSR 不运行副作用。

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

辅助函数创建副作用时传入显式键。重复调用应使用不同的键，使每次设置都有自己的清理函数。

```rust
cx.use_effect("focus-draft", (), move |commands| {
    field.focus(commands);
    None
});
```

[Rustdoc 中的签名](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_effect)

#### `use_debug_value`

在组件检查器中显示连接状态等值。

传入格式化值的闭包。调试构建会调用它。

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn filter(cx: &mut Scope<'_>) -> Node {
    let active = use_state(|| false);
    let toggle = on_press(|event| {
        active.update(event, |previous| !previous);
    });
    let status = if *active.get() { "Open only" } else { "All" };
    use_debug_value(|| status.to_owned());
    view! { <Button action={toggle} label={status} /> }
}
```

需要在检查器中区分多个调试值时，添加标签。

```rust
cx.use_debug_value("Task filter", || status.to_owned());
```

[Rustdoc 中的签名](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_debug_value)

### 值引用与元素引用

#### `use_ref`

保存不影响视图的可变数据，例如请求令牌。

同一组件实例的同一槽位返回同一个 `Rc<RefCell<T>>`。通过引用写入不会安排重新渲染。在处理下一个事件前结束借用。

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn submit(cx: &mut Scope<'_>) -> Node {
    let attempts = use_ref(|| 0_u32);
    let action = on_press(|_| {
        let previous = *attempts.borrow();
        *attempts.borrow_mut() = previous.saturating_add(1);
    });
    view! { <Button action={action} label="Submit" /> }
}
```

如果辅助函数为每一行保存独立的引用，请为每行指定显式键。

```rust
let attempts = cx.use_ref(&format!("attempts-{row_id}"), || 0_u32);
```

[Rustdoc 中的签名](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_ref)

#### `use_element_ref`

通过其他控件聚焦输入框或选中其中的一段文字。

通过 JSX 的 `reference` 属性绑定引用。在事件处理函数或提交后的副作用中发送命令。引用的节点必须已挂载在同一窗口中，且支持该操作。

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn form(cx: &mut Scope<'_>) -> Node {
    let field = use_element_ref();
    let focus = on_press(|event| {
        field.focus(event.commands);
        field.select_all(event.commands);
    });
    view! {
        <View class="gap-2">
            <Input reference={field} placeholder="Order code" />
            <Button action={focus} label="Select code" />
        </View>
    }
}
```

如果循环在同一作用域为每一行创建焦点目标，请使用稳定的条目键。

```rust
let field = cx.use_element_ref(&format!("order-code-{row_id}"));
```

[Rustdoc 中的签名](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_element_ref)

#### `use_imperative_ref`

在父组件中创建一个类型化引用，用于调用子组件公开的命令。

把引用传给子组件。子组件公开句柄前和卸载后，`current()` 返回 `None`。

```rust
use ffcrate::{
    Node, component,
    hooks::{ElementRef, ImperativeRef, Scope},
    view,
};

struct EditorCommands {
    input: ElementRef,
}

#[component]
fn editor(cx: &mut Scope<'_>, output: &ImperativeRef<EditorCommands>) -> Node {
    let input = use_element_ref();
    use_imperative_handle(output, input, move || EditorCommands { input });
    view! { <Input reference={input} placeholder="Order" /> }
}

#[component]
fn form(cx: &mut Scope<'_>) -> Node {
    let editor_ref = use_imperative_ref::<EditorCommands>();
    let focus = on_press(|event| {
        if let Some(editor) = editor_ref.current() {
            editor.input.focus(event.commands);
        }
    });
    let field = cx.child("editor", |cx| editor(cx, &editor_ref));
    view! {
        <View class="gap-2">
            {field}
            <Button action={focus} label="Focus editor" />
        </View>
    }
}
```

如果父组件的辅助函数在同一作用域为多个子实例创建句柄，请命名引用。

```rust
let editor_ref = cx.use_imperative_ref::<EditorCommands>(&format!("editor-{row_id}"));
```

[Rustdoc 中的签名](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_imperative_ref)

#### `use_imperative_handle`

从子组件公开特定操作，例如聚焦编辑器。

子组件在提交后创建句柄。依赖项变化时会替换旧句柄，卸载时会清空引用。

```rust
use ffcrate::{
    Node, component,
    hooks::{ElementRef, ImperativeRef, Scope},
    view,
};

struct EditorCommands {
    input: ElementRef,
}

#[component]
fn editor(cx: &mut Scope<'_>, output: &ImperativeRef<EditorCommands>) -> Node {
    let input = use_element_ref();
    use_imperative_handle(output, input, move || EditorCommands { input });
    view! { <Input reference={input} placeholder="Order" /> }
}

#[component]
fn form(cx: &mut Scope<'_>) -> Node {
    let editor_ref = use_imperative_ref::<EditorCommands>();
    let focus = on_press(|event| {
        if let Some(editor) = editor_ref.current() {
            editor.input.focus(event.commands);
        }
    });
    let field = cx.child("editor", |cx| editor(cx, &editor_ref));
    view! {
        <View class="gap-2">
            {field}
            <Button action={focus} label="Focus editor" />
        </View>
    }
}
```

在没有 `#[component]` 的辅助函数中创建句柄时，请指定显式发布键。

```rust
cx.use_imperative_handle("editor-commands", output, input, move || EditorCommands { input });
```

[Rustdoc 中的签名](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_imperative_handle)

### 事件

#### `on_press`

处理按钮或可按压控件的激活。

把返回的 ID 作为控件的 `action` 传入。分发时，处理函数收到一个 `HookEvent`，其中包含操作、模型和宿主命令。

```rust
use ffcrate::{Node, component, view};

#[component]
fn counter() -> Node {
    let count = use_state(|| 0_u32);
    let add = on_press(|event| {
        count.update(event, |value| value.saturating_add(1));
    });
    view! { <Button action={add} label={format!("Count {}", count.get())} /> }
}
```

如果其他调用方已用此键定位处理函数，请保留现有的操作键。

```rust
let add = cx.on_press("increment", |event| count.update(event, |n| n.saturating_add(1)));
```

[Rustdoc 中的签名](/api/rust/ffcrate/hooks/struct.Scope.html#method.on_press)

#### `on`

处理特定类型的事件，例如输入框内容变化。

把返回的 ID 作为控件的 `action` 传入。ID 和 `ActionKind` 同时匹配时才运行处理函数。

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn search(cx: &mut Scope<'_>) -> Node {
    let query = use_state(String::new);
    let change = on(ActionKind::Change, |event| {
        query.set(event, event.action.value.clone());
    });
    let input = query.get().clone();
    let matches = use_memo(input.clone(), || {
        let needle = input.trim().to_lowercase();
        ["Atlas", "Notebook", "Wayfinder"]
            .into_iter()
            .filter(|item| item.to_lowercase().contains(&needle))
            .collect::<Vec<_>>()
    });
    view! {
        <View class="gap-2">
            <Field action={change} label="Search projects" value={input} />
            <Text text={matches.join(", ")} />
        </View>
    }
}
```

同一个控件将不同类型的事件发送给不同的处理函数时，请使用相同的显式操作键。

```rust
let edit = cx.on("search", ActionKind::Change, update_query);
cx.on("search", ActionKind::Submit, submit_query);
```

[Rustdoc 中的签名](/api/rust/ffcrate/hooks/struct.Scope.html#method.on)

### 上下文、服务与数据源

#### `use_context`

读取子树中的共享值，例如屏幕设置。

`Context<T>` 定义名称、类型和默认值。后代组件读取最近的提供者所设定的值。

```rust
use ffcrate::{
    Node, component,
    hooks::{Context, Scope},
    view,
};

static WORKSPACE: Context<&'static str> = Context::new("example.workspace", || "Unassigned");

#[component]
fn badge(cx: &mut Scope<'_>) -> Node {
    let workspace = use_context(&WORKSPACE);
    view! { <Text text={*workspace} /> }
}

#[component]
fn page(cx: &mut Scope<'_>) -> Node {
    let personal = use_state(|| false);
    let switch = on_press(|event| personal.update(event, |value| !value));
    let workspace = if *personal.get() { "Personal" } else { "Team" };
    let badge = cx.provide_context(&WORKSPACE, workspace, |cx| cx.child("badge", badge));
    view! {
        <View class="gap-2">
            {badge}
            <Button action={switch} label="Switch workspace" />
        </View>
    }
}
```

[Rustdoc 中的签名](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_context)

#### `provide_context`

为屏幕或较小的子树设置上下文值。

在提供者闭包中构建子节点。分发事件时保持相同的嵌套结构，确保事件处理函数读取同一上下文。

```rust
use ffcrate::{
    Node, component,
    hooks::{Context, Scope},
    view,
};

static WORKSPACE: Context<&'static str> = Context::new("example.workspace", || "Unassigned");

#[component]
fn badge(cx: &mut Scope<'_>) -> Node {
    let workspace = use_context(&WORKSPACE);
    view! { <Text text={*workspace} /> }
}

#[component]
fn page(cx: &mut Scope<'_>) -> Node {
    let personal = use_state(|| false);
    let switch = on_press(|event| personal.update(event, |value| !value));
    let workspace = if *personal.get() { "Personal" } else { "Team" };
    let badge = cx.provide_context(&WORKSPACE, workspace, |cx| cx.child("badge", badge));
    view! {
        <View class="gap-2">
            {badge}
            <Button action={switch} label="Switch workspace" />
        </View>
    }
}
```

[Rustdoc 中的签名](/api/rust/ffcrate/hooks/struct.Scope.html#method.provide_context)

#### `use_service`

按类型查找依赖项，例如当前屏幕的数据源。

最近的覆盖设置优先于应用级绑定。在屏幕边界处理 `MissingService`，向用户说明失败原因。

```rust
use ffcrate::{Node, hooks::Scope, view};
use std::rc::Rc;

struct WorkspaceName(&'static str);

fn workspace(cx: &mut Scope<'_>) -> Node {
    let label = cx
        .use_service::<WorkspaceName>()
        .map_or("Personal", |name| name.0);
    view! { <Text text={label} /> }
}

fn project(cx: &mut Scope<'_>) -> Node {
    cx.provide_services(
        |services| services.insert(Rc::new(WorkspaceName("Design"))),
        |cx| cx.child("workspace", workspace),
    )
}
```

[Rustdoc 中的签名](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_service)

#### `provide_services`

为局部范围提供实现，例如给测试中的屏幕指定模拟数据源。

用 `Services::insert` 注册覆盖项，再在服务作用域内构建后代组件。其他绑定仍从父作用域解析。

```rust
use ffcrate::{Node, hooks::Scope, view};
use std::rc::Rc;

struct WorkspaceName(&'static str);

fn workspace(cx: &mut Scope<'_>) -> Node {
    let label = cx
        .use_service::<WorkspaceName>()
        .map_or("Personal", |name| name.0);
    view! { <Text text={label} /> }
}

fn project(cx: &mut Scope<'_>) -> Node {
    cx.provide_services(
        |services| services.insert(Rc::new(WorkspaceName("Design"))),
        |cx| cx.child("workspace", workspace),
    )
}
```

[Rustdoc 中的签名](/api/rust/ffcrate/hooks/struct.Scope.html#method.provide_services)

#### `use_sync_external_store`

使组件与可能在场景之外改变的外部数据源保持同步。

提供数据源标识、可取消的订阅，以及读取客户端和服务器快照的函数。写入后调用 `StoreSignal::notify`。水合时的首次渲染使用服务器快照。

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

为辅助函数创建的每个订阅指定独立的槽位键。另传存储标识，在数据源变化时替换订阅。

```rust
let revision = cx.use_sync_external_store(
    "orders-feed", store_id, subscribe, snapshot, server_snapshot,
);
```

[Rustdoc 中的签名](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_sync_external_store)

### 窗口测量

#### `use_safe_area`

读取内容周围剩余的安全区边距，例如手机刘海占用的区域。启用 `safe-area` 特性。

首次测量前，值可能为 `None`。只应用一次剩余边距。宿主单独测量键盘遮挡范围。

```rust
#[cfg(feature = "safe-area")]
fn inset_panel(cx: &mut ffcrate::hooks::Scope<'_>) -> ffcrate::Node {
    let insets = cx
        .use_safe_area()
        .unwrap_or(ffcrate::SafeArea::ZERO)
        .insets();
    let padding = ffcrate::Edges {
        top: insets.top() + 12.0,
        bottom: insets.bottom() + 12.0,
        left: insets.left() + 12.0,
        right: insets.right() + 12.0,
    };
    ffcrate::view! {
        <View class="bg-canvas" padding_edges={padding}>
            <Heading level={1} text="Orders" />
        </View>
    }
}
```

[Rustdoc 中的签名](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_safe_area)

#### `use_dimensions`

根据实测窗口尺寸选择布局，例如在宽度小于 700 px 时使用紧凑布局。

使用 `content()` 获取场景可用区域，使用 `window()` 获取整个窗口。`viewport` 特性包含尺寸和方向 API。

```rust
#[cfg(all(feature = "dimensions", feature = "orientation"))]
fn window_size(cx: &mut ffcrate::hooks::Scope<'_>) -> ffcrate::Node {
    let width = cx
        .use_dimensions()
        .map_or(0.0, |size| size.content().width());
    let status = if width >= 700.0 { "Wide" } else { "Compact" };
    ffcrate::view! { <Text text={status} /> }
}
```

[Rustdoc 中的签名](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_dimensions)

#### `use_orientation`

读取界面方向和设备的实际朝向。

旋转锁定时，`screen` 可能保持竖屏，而 `device` 已经横置。处理首次测量前的 `None`。

```rust
#[cfg(all(feature = "dimensions", feature = "orientation"))]
fn orientation_status(cx: &mut ffcrate::hooks::Scope<'_>) -> ffcrate::Node {
    let status = cx.use_orientation().map_or_else(
        || "Orientation unavailable".into(),
        |value| format!("Screen {:?}", value.screen),
    );
    ffcrate::view! { <Text text={status} /> }
}
```

[Rustdoc 中的签名](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_orientation)

#### `use_viewport`

从宿主的同一份测量快照获取窗口尺寸、方向和安全区边距。

旋转时如果布局依赖多个数值，请使用该快照。`snapshot.safe_area()` 读取同一版本的边距。

```rust
#[cfg(all(feature = "dimensions", feature = "orientation"))]
fn geometry_status(cx: &mut ffcrate::hooks::Scope<'_>) -> ffcrate::Node {
    let status = match cx.use_viewport() {
        Some(snapshot) => format!(
            "{} px · {:?} · revision {}",
            snapshot.dimensions.content().width(),
            snapshot.orientation.screen,
            snapshot.revision
        ),
        None => "Waiting for window measurement".to_owned(),
    };
    ffcrate::view! { <Text text={status} /> }
}
```

[Rustdoc 中的签名](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_viewport)

### 后台任务

#### `use_worklet`

将组件绑定到宿主中注册的命名后台程序。

该钩子返回程序句柄。在事件处理函数中调用 `spawn` 创建线程，再调用 `run` 提交任务。运行示例之前，先[Register the background program](/zh-hans/libraries/worklets/)。

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

// Register the worker implementation under this ID in the host.
const PROGRAM: u64 = 39_202;

#[component]
fn calculate(cx: &mut Scope<'_>) -> Node {
    let status = use_state(|| "Idle".to_owned());
    let worker = use_worklet(PROGRAM);
    let run = on_press(|event| {
        status.set(event, "Running".to_owned());
        worker.spawn(event);
        worker.run(event, "48");
    });
    let cancel = on_press(|event| worker.cancel(event));
    cx.on_worklet(&worker, |event| match event.action.kind {
        ActionKind::WorkletProgress
        | ActionKind::WorkletSucceeded
        | ActionKind::WorkletFailed => status.set(event, event.action.value.clone()),
        ActionKind::WorkletCancelled => status.set(event, "Cancelled".to_owned()),
        _ => {}
    });
    view! {
        <View class="gap-2">
            <Text text={status.get()} />
            <Row class="gap-2">
                <Button action={run} label="Calculate" />
                <Button action={cancel} label="Cancel" />
            </Row>
        </View>
    }
}
```

传入易辨识的线程名称，以便在诊断工具中找到它，或在局部变量重命名后保留线程 ID。

```rust
let worker = cx.use_worklet("Order export", PROGRAM);
```

[Rustdoc 中的签名](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_worklet)

#### `on_worklet`

根据工作线程报告的进度、完成或失败状态更新界面。

从 `event.action.kind` 读取状态、从 `event.action.value` 读取消息数据。处理取消和失败。如果任务可能并行执行，在消息中包含任务 ID。

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

// Register the worker implementation under this ID in the host.
const PROGRAM: u64 = 39_202;

#[component]
fn calculate(cx: &mut Scope<'_>) -> Node {
    let status = use_state(|| "Idle".to_owned());
    let worker = use_worklet(PROGRAM);
    let run = on_press(|event| {
        status.set(event, "Running".to_owned());
        worker.spawn(event);
        worker.run(event, "48");
    });
    let cancel = on_press(|event| worker.cancel(event));
    cx.on_worklet(&worker, |event| match event.action.kind {
        ActionKind::WorkletProgress
        | ActionKind::WorkletSucceeded
        | ActionKind::WorkletFailed => status.set(event, event.action.value.clone()),
        ActionKind::WorkletCancelled => status.set(event, "Cancelled".to_owned()),
        _ => {}
    });
    view! {
        <View class="gap-2">
            <Text text={status.get()} />
            <Row class="gap-2">
                <Button action={run} label="Calculate" />
                <Button action={cancel} label="Cancel" />
            </Row>
        </View>
    }
}
```

[Rustdoc 中的签名](/api/rust/ffcrate/hooks/struct.Scope.html#method.on_worklet)

## 限制

- 效果需要一个主机，导致 commit. 在服务器 HTML 的登录时，副作用不会发起。
