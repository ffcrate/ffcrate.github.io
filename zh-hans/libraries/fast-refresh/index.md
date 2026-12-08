# Fast Refresh

在开发期间重新加载兼容的 Rust 场景，保留原生宿主的状态。

平台 — macOS → Windows.

开发宿主监视场景包，增量重建，并在校验 ABI 后加载新模块。

修改视图或处理函数时，保留兼容的键和状态类型。改动宿主或场景 ABI 时需要重新构建宿主。

## 快速开始

macOS 或 Windows · debug 个人资料

```sh
cargo run --locked --offline -p ffcrate-gallery
```

在本地主机中，留下文本在字段中，然后将签名更改为画廊/场景。

## JSX

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let revision = use_state(|| 1_u32);
    let draft = use_state(|| String::from("Project Atlas"));
    let replace = on_press(|e| {
        revision.update(e, |value| if *value == 1 { 2 } else { 1 })
    });
    let edit = on(ActionKind::Change, |e| {
        draft.set(e, e.action.value.clone())
    });
    let caption = if *revision.get() == 1 {
        "Comment · v1"
    } else {
        "Project note · v2"
    };

    view! {
        <Column gap={9.0}>
            <Field key={41} action={edit} label={caption} value={draft.get().as_str()}/>
            <Button key={replace} action={replace} label="Switch view version"/>
            <Text wrap={true} text="The draft keeps its state under key 41."/>
        </Column>
    }
}
```

## 使用量

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let revision = use_state(|| 1_u32);
    let draft = use_state(|| String::from("Project Atlas"));
    let replace = on_press(|e| {
        revision.update(e, |value| if *value == 1 { 2 } else { 1 })
    });
    let edit = on(ActionKind::Change, |e| {
        draft.set(e, e.action.value.clone())
    });
    let caption = if *revision.get() == 1 {
        "Comment · v1"
    } else {
        "Project note · v2"
    };

    view! { <Column gap={8.0}>
        <Field key={41} action={edit} label={caption} value={draft.get().as_str()}/>
        <Button key={replace} action={replace} label="Switch view version"/>
    </Column> }
}
```

## Rust API

### 主机和连接

- [`Watch`](/api/rust/ffcrate/live/struct.Watch.html) 注册开发过程中要遵循的路径.
- [`Reloadable`](/api/rust/ffcrate/live/struct.Reloadable.html) - 以现成兼容装配取代现场的实现.
- [`export_scene!`](/api/rust/ffcrate/macro.export_scene.html) - 输出替换模块的输入点.
- [`Scene::refresh`](/api/rust/ffcrate/trait.Scene.html#method.refresh) - 给予主持人接受场景更新的机会.

## 限制

- 改變 ABI 後，主機類型或原始資源的主機需要重新收集。
