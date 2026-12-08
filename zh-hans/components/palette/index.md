# Palette

选择色阶，或选择随当前主题变化的语义颜色角色。

平台 - macOS,Windows和网络.

[Storybook 控制器](/playground/components/palette/) · [内建实例](/playground/embed/components/palette/)

## JSX

```rust
use ffcrate::{ColorRole, Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>) -> Node {
    view! { <Column background_role={ColorRole::Surface} class="p-3 rounded-lg">
        <Text color_role={ColorRole::Positive} text="Task complete"/>
    </Column> }
}
```

## 示例

```rust
use ffcrate::{ColorRole, Node, Track, hooks::Scope, view};

fn palette(cx: &mut Scope<'_>) -> Node {
    let highlighted = match knob(cx, "palette", "tone") {
        "positive" => ColorRole::Positive,
        "danger" => ColorRole::Danger,
        _ => ColorRole::Accent,
    };
    let height = knob(cx, "palette", "scale").parse::<f32>().unwrap_or(36.0);
    let swatches = [
        (highlighted.name(), highlighted, ColorRole::OnAccent),
        ("Surface", ColorRole::Surface, ColorRole::Text),
        ("Control", ColorRole::Control, ColorRole::Text),
    ]
    .map(|(name, background, text)| {
        view! {
            <Text text={name} height={height} font_size={12.0} padding={8.0} radius={8.0}
                  background_role={background} color_role={text}/>
        }
    });
    view! {
        <Grid class="gap-2" columns={[Track::Fr(1.0); 3]}>{swatches}</Grid>
    }
}
```

## 方法

- `ColorRole::shade`(`Theme → (Hue, u16)`)——显示所选主题中角色的规模和阶段.
- `ColorRole::resolve / Hue::color`(`Theme / u16 → Color`)——返回角色的颜色或比例尺的常色.
- `Node::theme`(`Theme`)——指定一个光线或暗色的主题到子树上.

### 主题的角色

按钮和文本的颜色通过角色，例如`Accent`和`OnAccent` 时，主题 FFCrate 会显示所需的色彩。

### 固定色阶

`Hue::color`选择一个特定的尺寸，使用它为永久的商标颜色，状态，中立背景和常规文本更方便通过`ColorRole`设置。

[Rust API](/api/rust/ffcrate/enum.ColorRole.html)
