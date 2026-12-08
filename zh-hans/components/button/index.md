# Button

用文字或图标按钮触发操作，执行期间显示加载状态。

平台 - macOS,Windows和网络.

[Storybook 控制器](/playground/components/button/) · [内建实例](/playground/embed/components/button/)

## JSX

```rust
use ffcrate::{ButtonVariant, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let enabled = use_state(|| true);
    let run = on_press(|e| enabled.set(e, false));
    view! {
        <Button key={run} action={run} label="Start exporting"
                variant={ButtonVariant::Primary} enabled={*enabled.get()}/>
    }
}
```

## 示例

```rust
use ffcrate::{Align, ButtonVariant, Node, component, hooks::Scope, view};

#[component]
fn button(cx: &mut Scope<'_>) -> Node {
    let saved = use_state(|| false);
    let save = on_press(|e| saved.set(e, true));
    let label = if *saved.get() {
        "preserved"
    } else {
        "Keeping the report"
    };
    view! {
        <Column align={Align::Center}>
            <Button key={save} action={save} label={label}
                    variant={ButtonVariant::Primary} enabled={!*saved.get()}/>
        </Column>
    }
}
```

## 方法

- `new`(`(u64, u64, impl Into<String>)`)——按键键,按动作ID和可见文本.
- `variant`(`ButtonVariant`)——动作的颜色和视觉重量.
- `size / shape`(`ButtonSize / ButtonShape`)——密度和形状,枕头和广场也可用.
- `enabled / loading`(`bool / bool`)——可用性和待完成.
- `selected` (`bool`) — 切换命令的当前值.
- `leading / trailing`(`Node`)——签名前或签名后的图标.
- `touch_target`(`bool`)——增加最小紧迫区域.
- `align_content`(`Align`)——文本和图标在按钮内的水平位置.

### 选项

选择`Primary`为主动作，`Secondary`或`Outline`为邻近按钮，`Ghost`为视觉重量小动作，`Danger`为删除。

### 尺寸和传感器输入

可用的尺寸从`Xs`到`Xl`与 22、26、32、38 和 44 逻辑像素的高度。属性`touch_target`将区域扩展到 48。在整个宽度按钮时，请使用扩展式 Column。在固定宽度中，请在标签 Button 中设置属性`width`。

### 状态

`loading(true)` 保留标签，并阻止在操作完成前重复激活。`enabled(false)` 禁用操作，并将按钮显示为弱化状态。可切换操作的当前状态通过 `selected` 传入。

### 图标与键盘操作

使用 `leading` 或 `trailing` 将图标放在标签前或标签后。纯图标按钮需要传入 `icon={<Icon …/>}`，并在 `label` 中提供无障碍名称。在 Web 和桌面端，按 Enter 或空格可激活按钮。

[Rust API](/api/rust/ffcrate/struct.Button.html)
