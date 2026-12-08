# RadioGroup

在组选项中保留一个选中值，支持用方向键切换。

平台 - macOS,Windows和网络.

[Storybook 控制器](/playground/components/radio-group/) · [内建实例](/playground/embed/components/radio-group/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let night = use_state(|| false);
    let morning = on_press(|e| night.set(e, false));
    let evening = on_press(|e| night.set(e, true));
    view! {
        <RadioGroup key={cx.action("project")} label="Project">
            <Radio key={morning} action={morning} label="Morning." checked={!*night.get()}/>
            <Radio key={evening} action={evening} label="Nighttime" checked={*night.get()}/>
        </RadioGroup>
    }
}
```

## 示例

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn radio_group(cx: &mut Scope<'_>) -> Node {
    let downtime = use_state(|| false);
    let production = on_press(|e| downtime.set(e, false));
    let stoppage = on_press(|e| downtime.set(e, true));
    view! {
        <RadioGroup key={22} label="Indicator">
            <Radio key={production} action={production} label="Completed" checked={!*downtime.get()}/>
            <Radio key={stoppage} action={stoppage} label="Pending" checked={*downtime.get()}/>
        </RadioGroup>
    }
}
```

## 方法

- `new`(`(U64, text, Iterable<Radio>)`)——按导航顺序排列组合键,名称和选项.
- `Radio::enabled`(`bool`) – 从组键盘导航中排除了关闭选项.

### 一种选择模式

指定`checked`每 Radio 与所选择的选项 ID 进行比较. 按下时，输入 ID 以便指标同时更新。

### 键盘

在 DOM 组占据一个位置按 Tab 顺序。 射击器将焦点和选择转移到可用的选项。

[Rust API](/api/rust/ffcrate/struct.RadioGroup.html)
