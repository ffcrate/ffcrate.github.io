# Input

编辑单行文本，将变更发送给场景。

平台 - macOS,Windows和网络.

[Storybook 控制器](/playground/components/input/) · [内建实例](/playground/embed/components/input/)

## JSX

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let value = use_state(String::new);
    let edit = on(ActionKind::Change, |e| value.set(e, e.action.value.clone()));
    view! { <Input key={edit} action={edit} text={value.get().as_str()} placeholder="Find an order."/> }
}
```

## 示例

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn input(cx: &mut Scope<'_>) -> Node {
    let query = use_state(String::new);
    let edit = on(ActionKind::Change, |e| {
        query.set(e, e.action.value.clone())
    });
    view! {
        <Column gap={9.0}>
            <Input key={edit} action={edit} accessible_name="Find a project" placeholder="Project" text={query.get().as_str()}/>
            <Text text={format!("Search: {}", query.get())}/>
        </Column>
    }
}
```

## 方法

- `key / action`(`u64`)——稳定编辑器密钥和事件ID.
- `text / placeholder`(`impl Into<String>`)——在场景构造中的含义和空域中的提示.
- `document`(`RichDocument`)——原生和Canvas渲染器中格式化的内容.

### 短暂的意义

使用订单号、搜索和单步笔记，转载`key`和`action`以便编辑集中并更新所需的模型字段。

### 名称和事件

添加`accessible_name`或使用 Field 与可见的签名。 按方向，场景会得到`ActionKind::Change`与文本在`Action::value`。

[Rust API](/api/rust/ffcrate/struct.Node.html#method.input)
