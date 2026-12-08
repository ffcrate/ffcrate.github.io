# ButtonGroup

把相邻按钮组合显示，各自保留独立操作。

平台 - macOS,Windows和网络.

[Storybook 控制器](/playground/components/button-group/) · [内建实例](/playground/embed/components/button-group/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, previous: u64, next: u64) -> Node {
    view! {
        <ButtonGroup>
            <Button key={previous} action={previous} label="Back to"/>
            <Button key={next} action={next} label="Next."/>
        </ButtonGroup>
    }
}
```

## 示例

```rust
use ffcrate::{Align, BuiltinIcon, Node, component, hooks::Scope, view};

#[component]
fn button_group(cx: &mut Scope<'_>) -> Node {
    let count = use_state(|| 2_i32);
    let down = on_press(|e| count.update(e, |n| (n - 1).max(0)));
    let up = on_press(|e| count.update(e, |n| n.saturating_add(1)));
    view! {
        <Column align={Align::Center} gap={9.0}>
            <ButtonGroup>
                <Button key={down} action={down} label="Decrease" icon={BuiltinIcon::Minus}/>
                <Button key={up} action={up} label="Increase" icon={BuiltinIcon::Plus}/>
            </ButtonGroup>
            <Text text={format!("Instances: {}", count.get())}/>
        </Column>
    }
}
```

## 方法

- `new`(`Iterable<Button>`)——按视觉组顺序排列的按钮.
- `Button::selected`(`bool`)——在组控制模式时标记活动按钮.

### 相关行动

组将按钮放在一个行中，最小的分辨率和直角，适合在记录或共享的工具之间进行过渡。

### 关键与行动

每个按钮设置一个独特的密钥和自己的操作 ID. 在模型中保存选择状态并将特定按钮`selected`传输。 使用 RadioGroup 来选择与通用键盘导航相互排除。

[Rust API](/api/rust/ffcrate/struct.ButtonGroup.html)
