# 样式

用随明暗主题变化的语义颜色，以及控制间距、布局和状态的工具类。

平台 — macOS → Windows → Web.

需要随主题变化的颜色使用语义角色。想让图表系列在两种主题下保持同色时，选固定颜色。

类可以设置颜色、间距、布局和交互状态。通过 Rust 属性传入尺寸和取决于状态的值。

## 快速开始

macOS 或 Windows · 从根存储

```sh
cargo run --locked --offline -p ffcrate-gallery
```

在 Semantic tokens 中，比较在光明和黑暗主题中的每个角色。

## JSX

```rust
use ffcrate::{ColorRole, Node, Theme, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let dark = use_state(|| false);
    let toggle = on_press(|e| dark.update(e, |value| !value));
    let theme = if *dark.get() {
        Theme::Dark
    } else {
        Theme::Light
    };

    view! {
        <Column theme={theme} padding={15.0} gap={9.0} radius={10.0}
                background_role={ColorRole::Surface}>
            <Text text="Project ready" color_role={ColorRole::Positive}/>
            <Button key={toggle} action={toggle} label="Switch panel theme"/>
        </Column>
    }
}
```

## 使用量

```rust
use ffcrate::{Node, Theme, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let dark = use_state(|| false);
    let toggle = on_press(|e| dark.update(e, |value| !value));
    let theme = if *dark.get() {
        Theme::Dark
    } else {
        Theme::Light
    };

    view! {
        <Column theme={theme} class="p-3 gap-2 bg-accent rounded-lg">
            <Text class="text-on-accent" text="Accent color role"/>
            <Button key={toggle} action={toggle} label="Light / dark"/>
        </Column>
    }
}
```

## Rust API

### 颜色和主题

- [`Theme`](/api/rust/ffcrate/enum.Theme.html) - 光和暗图案.
- [`ColorRole::resolve`](/api/rust/ffcrate/enum.ColorRole.html#method.resolve) 选择特定主题中语义角色的颜色.
- [`Hue`](/api/rust/ffcrate/enum.Hue.html) 图形和可视化的固定比例尺.

### 班级和风格

- [`classes!`](/api/rust/ffcrate/macro.classes.html) 装配阶段检查公用事业.
- [`StyleRule`](/api/rust/ffcrate/struct.StyleRule.html) 具有应用条件的财产价值.
- [`Node::theme`](/api/rust/ffcrate/struct.Node.html#method.theme) - 将主题指定给子树.

## 限制

- 使用接口状态 ColorRole 对于固定数据规模，请从 Hue 获取阴影。
