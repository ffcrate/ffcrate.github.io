# TitleBar

给自定义窗口外框添加可拖动的标题区域。

平台为macOS和Windows.

[Storybook 控制器](/playground/components/title-bar/) · [内建实例](/playground/embed/components/title-bar/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, title: &str) -> Node {
    view! { <TitleBar><Text text={title}/></TitleBar> }
}
```

## 示例

```rust
use ffcrate::{ActionKind, Align, ColorRole, Gesture, Node, component, hooks::Scope, view};

#[component]
fn title_bar(cx: &mut Scope<'_>) -> Node {
    let x = use_state(|| 0_f32);
    let y = use_state(|| 0_f32);
    let pan = on(ActionKind::PanMove, |event| {
        if let Some(gesture) = event.action.gesture {
            x.update(event, |offset| {
                (offset + gesture.delta.x).clamp(-20.0, 20.0)
            });
            y.update(event, |offset| {
                (offset + gesture.delta.y).clamp(-32.0, 32.0)
            });
        }
    });
    let restore = on_press(|e| restore_window(e, "title-bar"));
    let bar = view! {
        <TitleBar key={pan} action={pan} gestures={Gesture::PAN} background_role={ColorRole::Control}>
            <Text text="Project summary"/>
        </TitleBar>
    };
    preview_window(
        bar,
        knob(cx, "title-bar", "window-mode"),
        restore,
        *x.get(),
        *y.get(),
    )
}

fn preview_window(bar: Node, mode: &str, restore: u64, x: f32, y: f32) -> Node {
    if mode == "minimized" || mode == "closed" {
        let status = if mode == "closed" {
            "The window closed"
        } else {
            "The window turned"
        };
        return view! {
            <Column align={Align::Center} gap={9.0}>
                <Text text={status}/>
                <Button key={restore} action={restore} label="Open the window"/>
            </Column>
        };
    }
    if mode == "maximized" {
        view! {
            <Column gap={6.0} radius={11.0} border_role={ColorRole::Border}
                    background_role={ColorRole::Surface} height={142.0}>
                {bar}
                <Text text="The window opened" padding={13.0}/>
            </Column>
        }
    } else {
        view! {
            <Column align={Align::Center}>
                <Column gap={6.0} radius={11.0} border_role={ColorRole::Border}
                        background_role={ColorRole::Surface} translate={(x, y)}>
                    {bar}
                    <Text text="Working area" padding={13.0}/>
                </Column>
            </Column>
        }
    }
}
```

## 方法

- `WindowSpec::custom_chrome`(`bool`)——包括自定义窗口设计.
- `Node::title_bar`(`() → Node`) – 构建带有拖动区域的盖.
- `window_drag_region`(`bool`)——标注一个额外的系统拖放区域.

### 自定义标题栏

创建一个窗口`WindowSpec::custom_chrome(true)`。 将应用程序名称、导航命令和系统按钮放在帽子上. 留下一个空白的空间，以便在窗口中重新冲动。

### 在桌面系统中测试

打开桌面在原始 Storybook 并检查冲动，旋转和全屏模式. 帽子的颜色可以从相同的角色与面板背景选择。

[Rust API](/api/rust/ffcrate/struct.Node.html#method.title_bar)
