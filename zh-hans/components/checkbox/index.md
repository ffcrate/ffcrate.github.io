# Checkbox

显示选中、未选中或部分选中的状态，例如用于全选。

平台 - macOS,Windows和网络.

[Storybook 控制器](/playground/components/checkbox/) · [内建实例](/playground/embed/components/checkbox/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let archived = use_state(|| false);
    let toggle = on_press(|e| archived.update(e, |value| !value));
    view! { <Checkbox key={toggle} action={toggle} label="Enable the archive" state={*archived.get()}/> }
}
```

## 示例

```rust
use ffcrate::{Align, CheckState, Node, component, hooks::Scope, view};

#[component]
fn checkbox(cx: &mut Scope<'_>) -> Node {
    let checked = use_state(|| false);
    let toggle = on_press(|e| checked.update(e, |value| !value));
    view! {
        <Column align={Align::Center} gap={9.0}>
            <Checkbox key={toggle} action={toggle} label="Verify item count" state={*checked.get()}/>
            <Checkbox key={41} action={0} label="Part of the operations are ready." state={CheckState::Mixed}/>
            <Checkbox key={42} action={0} label="The report is closed." state={true} enabled={false}/>
        </Column>
    }
}
```

## 方法

- `new`(`(u64, u64, text, impl Into<CheckState>)`)——密钥,动作,签名和状态.
- `CheckState`(`Unchecked / Checked / Mixed`)——指标的三个状态: DOM使用假,真和混合值.
- `enabled`(`bool`)——切换可用性.

### 独立选择

保持模型中的头条`Press`时，重新计算值并在下一个转换时传输它。

### 混合状态

在列表标题中显示`CheckState::Mixed`当选部分行时，下一个按钮规则确定应用程序，例如选择所有，如果仅选部分。

[Rust API](/api/rust/ffcrate/struct.Checkbox.html)
