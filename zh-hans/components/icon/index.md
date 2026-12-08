# Icon

用选定的大小和颜色显示类型化图标集中的字形。

平台 - macOS,Windows和网络.

[Storybook 控制器](/playground/components/icon/) · [内建实例](/playground/embed/components/icon/)

## JSX

```rust
use crate::ControlIcon;
use ffcrate::{IconSize, Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Row gap={7.0}>
            <Icon glyph={ControlIcon::Checkmark} icon_size={IconSize::M}/>
            <Text text="Verified"/>
        </Row>
    }
}
```

## 示例

```rust
use crate::ControlIcon;
use ffcrate::{Align, ColorRole, IconSize, Node, hooks::Scope, view};

fn icon(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Row align={Align::Center} gap={8.0}>
            <Icon glyph={ControlIcon::Checkmark} icon_size={IconSize::L} color_role={ColorRole::Positive}/>
            <Text text="Project ready"/>
        </Row>
    }
}
```

## 方法

- `Node::icon`(`impl IconGlyph`)——一组图标中的enum值.
- `icon_size`(`IconSize`)——从Xs到Xl的Glyph大小.
- `color_role`(`ColorRole`)——单色甘油的颜色.

### 标签格里夫

從發生的圖標包中輸入 enum,並將特定值傳送到`Node::icon`。 類型存储符號代碼和字母家族，因此兩個套件可以在同一屏幕上使用。

### 颜色和可用的名称

`icon_size` 同时显示尺寸和边界. 颜色指定主题的角色. 没有伴随文本的图标，请给出一个名字或将其放在`Button::icon`与行动名称。

[Rust API](/api/rust/ffcrate/struct.Node.html#method.icon)
