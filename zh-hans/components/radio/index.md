# Radio

展示一组选项中的一个互斥选项。

平台 - macOS,Windows和网络.

[Storybook 控制器](/playground/components/radio/) · [内建实例](/playground/embed/components/radio/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, selected: bool) -> Node {
    let choose = on_press(|e| e.model.set("section", "offset"));
    view! { <Radio key={choose} action={choose} label="Offset printing" checked={selected}/> }
}
```

## 示例

```rust
use ffcrate::{Align, Node, component, hooks::Scope, view};

#[component]
fn radio(cx: &mut Scope<'_>) -> Node {
    let selected = use_state(|| false);
    let choose = on_press(|e| selected.set(e, true));
    view! {
        <Column align={Align::Center}>
            <Radio key={choose} action={choose} label="Design" checked={*selected.get()}/>
        </Column>
    }
}
```

## 方法

- `new`(`(U64, U64, text and bool)`)——密钥,动作,签名和选择的标志.
- `enabled`(`bool`)——该选项能否被激活?

### 一种选择

Radio 绘制一个集中的一个点选择 RadioGroup 要完整的集，将每个集中的 ID 传输到每个集中，并将所选的 ID 保留在模型中。

### 关闭点

操作不可用时，保留标签并设置 `enabled(false)`。在组的事件处理器中使用 `Action::target` 识别操作。

[Rust API](/api/rust/ffcrate/struct.Radio.html)
