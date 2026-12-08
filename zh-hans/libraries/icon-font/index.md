# 图标与 Icon Studio

将 SVG 轮廓转换为 TrueType 字体，对比字形和原始 SVG，并生成带类型的图标名。

平台 — macOS → Windows → Web.

CLI 将 SVG 轮廓转换为字体和具名 Rust 字形。在 Icon Studio 中，可以在可滚动网格中对比原始 SVG 和生成的字形。

一个应用可注册多种图标字体。每次使用字形时都可以设置大小和颜色。

## 快速开始

根源的仓库

```sh
cargo run --locked --offline -p ffcrate-icon-font --bin ffcrate-icon -- \
  --family "Factory Navigation" --enum NavIcon \
  --out target/docs-icons/navigation.ttf --bindings target/docs-icons/navigation.rs \
  --preview-dir target/docs-icons/originals \
  apps/storybook/assets/icon-source/arrow-left.svg \
  apps/storybook/assets/icon-source/arrow-right.svg \
  apps/storybook/assets/icon-source/sidebar.svg
```

目标/docs 图标将显示字体、字体 Rust 和输出字体。

## JSX

```rust
use ffcrate::{Align, ColorRole, IconSize, Node, component, hooks::Scope, view};
use ffcrate_gallery_scene::ControlIcon;

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let confirmed = use_state(|| false);
    let toggle = on_press(|e| confirmed.update(e, |value| !value));
    let (glyph, color) = if *confirmed.get() {
        (ControlIcon::Checkmark, ColorRole::Positive)
    } else {
        (ControlIcon::Moon, ColorRole::Accent)
    };

    view! {
        <Column align={Align::Center} gap={8.0}>
            <Icon glyph={glyph} icon_size={IconSize::L} color_role={color}/>
            <Button key={toggle} action={toggle} label="Change glyph"/>
        </Column>
    }
}
```

## 使用量

```rust
use ffcrate::{ColorRole, Node, component, hooks::Scope, view};
use ffcrate_gallery_scene::ControlIcon;

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let confirmed = use_state(|| false);
    let toggle = on_press(|e| confirmed.update(e, |value| !value));
    let (glyph, color) = if *confirmed.get() {
        (ControlIcon::Checkmark, ColorRole::Positive)
    } else {
        (ControlIcon::Moon, ColorRole::Accent)
    };

    view! {
        <Button key={toggle} action={toggle} label="Glyph from TTF"
                leading={<Icon glyph={glyph} color_role={color}/>}/>
    }
}
```

## Rust API

### 编辑器

- [`compile`](/api/rust/ffcrate_icon_font/fn.compile.html) - 从本地来源构建TTF和Rust描述.
- [`Options`](/api/rust/ffcrate_icon_font/struct.Options.html) Family, enum名称和现有的基字体.
- [`Pack`](/api/rust/ffcrate_icon_font/struct.Pack.html) 汇编结果和甘油数据.

### 连接和绘画

- [`register_font`](/api/rust/ffcrate/desktop/fn.register_font.html) - 在本地应用程序中连接您的字体。
- [`IconGlyph`](/api/rust/ffcrate/trait.IconGlyph.html) 键入符号和家族的通信.
- [`Node::icon`](/api/rust/ffcrate/struct.Node.html#method.icon) - 绘制带有主题和大小的格子.

## 限制

- 结合时，请提供静态 TrueType 到--base。原始 SVG 的颜色保留在原始的比较中，而发明的格利夫则继承了节点的颜色。
