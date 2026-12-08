# MenuBarExtra

从 macOS 菜单栏或 Windows 通知区域打开应用面板。

平台为macOS和Windows.

[Storybook 控制器](/playground/components/menu-bar-extra/) · [内建实例](/playground/embed/components/menu-bar-extra/)

## JSX

```rust
use ffcrate::{Node, WindowSpec, component, desktop::Application, desktop::MenuBarExtra, hooks::ComponentScene, hooks::Scope, view};

#[component]
fn status(_cx: &mut Scope<'_>) -> Node {
    view! { <Text text="Project Atlas is active"/> }
}

fn run() -> Result<(), String> {
    let panel = WindowSpec::new("state", "status", 230, 100);
    Application::new(ComponentScene::new(49, status))
        .menu_bar_extra(MenuBarExtra::new("Line status", panel))
        .run(WindowSpec::new("Activity", "main", 480, 320))
}
```

## 示例

```rust
use super::{example_parameter, store_key};
use ffcrate::{Align, ButtonVariant, ColorRole, GlobalId, Node, component, hooks::Scope, view};

#[component]
fn menu_bar_extra(cx: &mut Scope<'_>) -> Node {
    let open = knob(cx, "menu-bar-extra", "status-open") == "on";
    let toggle = on_press(|e| {
        let open =
            example_parameter(e.model, e.action.window, "menu-bar-extra", "status-open") == "on";
        e.model.set(
            store_key(e.action.window, "menu-bar-extra", "status-open"),
            if open { ":off" } else { ":on" },
        );
    });
    let bar = view! {
        <Row align={Align::Center} gap={6.0} padding={8.0} radius={8.0} background_role={ColorRole::Control}>
            <Text text="Status panel"/>
            <Spacer flex={1.0}/>
            <Button key={toggle} action={toggle} label="Project Atlas" variant={ButtonVariant::Ghost}
                    leading={Node::spacer().width(8.0).height(8.0).radius(4.0).background_role(ColorRole::Positive)}/>
        </Row>
    };
    let panel = open.then(|| view! {
        <Popover id={GlobalId::new(40)} anchor={toggle} label="Status panel" on_dismiss={toggle}>
            <Column gap={8.0}>
                <Text text="Project Atlas is active"/>
                <Button key={43} action={toggle} label="Hide"/>
            </Column>
        </Popover>
    });
    view! { <View>{bar}{panel}</View> }
}
```

## 方法

- `new`(`(title, WindowSpec)`)——系统单元的名称及其内容的窗口.
- `icon`(`impl Into<PathBuf>`)——Windows的AppKit或ICO图像路径.
- `Application::menu_bar_extra`(`MenuBarExtra`)——在本地主机中注册系统图标.

### 系统图标面板

使用 `menu_bar_extra` 注册 `MenuBarExtra`。点击系统图标可打开包含指定 FFCrate 场景的窗口。

### 关闭窗口后继续运行

只要带有系统图标的应用保持运行，`Worker` 服务就会继续工作。可以在菜单中添加退出操作。

[Rust API](/api/rust/ffcrate/desktop/struct.MenuBarExtra.html)
