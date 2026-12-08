# Form

将字段分组，通过一次提交操作发送它们的值。

平台 - macOS,Windows和网络.

[Storybook 控制器](/playground/components/form/) · [内建实例](/playground/embed/components/form/)

## JSX

```rust
use ffcrate::{ActionKind, Node, Semantic, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, field: Node) -> Node {
    let submitted = use_state(|| false);
    let submit = on_press(|e| submitted.set(e, true));
    // Browser submit and the press handler share the submit action ID.
    let submit_dom = cx.on("submit", ActionKind::Submit, |e| submitted.set(e, true));
    view! { <Form action={submit_dom} gap={10.0}>
        {field}
        <Button key={submit} action={submit} label="sending" semantic={Semantic::Submit}/>
        <Text text={if *submitted.get() { "Done" } else { "The Black" }}/>
    </Form> }
}
```

## 示例

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn form(cx: &mut Scope<'_>) -> Node {
    let draft = use_state(String::new);
    let sent = use_state(String::new);
    let edit = on(ActionKind::Change, |e| {
        draft.set(e, e.action.value.clone())
    });
    let save = on_press(|e| sent.set(e, draft.get().clone()));
    view! {
        <Form gap={9.0}>
            <Field key={edit} action={edit} label="Comment" value={draft.get().as_str()}/>
            <Button key={save} action={save} label="sending" enabled={!draft.get().trim().is_empty()}/>
            <Text text={format!("Submitted: {}", sent.get())}/>
        </Form>
    }
}
```

## 方法

- `Node::form`(`() → Node`)——带有HTML格式的语义列.
- `action`(`u64`)——Web格式提交标识符.
- `Semantic::Submit`(`Semantic`)——发送HTML表单的按钮的作用.

### 发送

输入容器`action`并注明按钮`Semantic::Submit`在网页上，格式发送`ActionKind::Submit`。在 Canvas 和原始场景中，处理`Press`按钮和`Submit`单步字段的同一存储场景。

### 数据和错误

将从`ActionKind::Change`的字段列入模型中，在发送时，请检查模型，将错误传递给 Field 并保存输入文本。

[Rust API](/api/rust/ffcrate/struct.Node.html#method.form)
