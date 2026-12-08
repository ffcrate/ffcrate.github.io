# Field

为输入框添加标签、辅助说明和校验消息。

平台 - macOS,Windows和网络.

[Storybook 控制器](/playground/components/field/) · [内建实例](/playground/embed/components/field/)

## JSX

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let note = use_state(String::new);
    let edit = on(ActionKind::Change, |e| note.set(e, e.action.value.clone()));
    view! { <Field key={edit} action={edit} label="Party number" value={note.get().as_str()}/> }
}
```

## 示例

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn field(cx: &mut Scope<'_>) -> Node {
    let code = use_state(|| String::from("42"));
    let edit = on(ActionKind::Change, |e| {
        code.set(e, e.action.value.clone())
    });
    let valid = code.get().parse::<u64>().is_ok_and(|n| n > 0);
    view! {
        <Field key={edit} action={edit} label="Project number" required value={code.get().as_str()}
               help={if valid { "The positive whole number" } else { "" }}
               error={if valid { "" } else { "Enter a number more than zero." }}/>
    }
}
```

## 方法

- `new`(`(u64, u64, impl Into<String>)`)——密钥,改变动作和签名.
- `value / placeholder`(`impl Into<String>`)——空域内的含义和提示.
- `kind`(`InputKind`)——文本,数字或日历输入DOM.
- `required / read_only / enabled`(`bool`)——强制,可访问的编辑和激活.
- `help / error`(`impl Into<String>`)——输入提示或验证结果.
- `multiline`(`() → Field`)——选择多行编辑器.

### 签名及状态

使用 Field 签名，提示和错误在一个字段旁边。 在 DOM 签名和描述与元素相关联，而`required`将传输到浏览器。

### 重要性和检查

保存值在模型中. 检查后输送`error` 错误取代提示`InputKind::Number` 和`Date` 选择单边字段类型 DOM 而原始应用程序则检查字符值在场景中。

[Rust API](/api/rust/ffcrate/struct.Field.html)
