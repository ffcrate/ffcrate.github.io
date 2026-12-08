# 桌面宿主

打开原生窗口，定制标题栏，并在菜单栏或通知区域显示控件。

平台 — macOS → Windows.

AppKit 和 Win32 宿主可打开多个窗口，调用系统文件对话框，读取剪贴板并注册自定义字体。

`MenuBarExtra` 从系统菜单栏或通知区域打开 FFCrate 面板。关闭所有窗口后，`Worker` 可以继续运行。

## 快速开始

macOS 或 Windows · 从根存储

```sh
cargo run --locked --offline -p ffcrate-gallery
```

在桌面上，打开第二个窗口，检查背景菜单和全屏模式。

## JSX

```rust
use ffcrate::{GlobalId, Node, WindowSpec, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let presented = use_state(|| false);
    let toggle = on_press(|e| presented.update(e, |value| !value));
    let spec = WindowSpec::new("Project inspector", "inspector", 520, 370).custom_chrome(true);

    let window = if *presented.get() {
        view! {
            <Dialog id={GlobalId::new(36)} title={spec.title} on_dismiss={toggle}>
                <Text text={format!("{} × {} · /{}", spec.width, spec.height, spec.route)}/>
            </Dialog>
        }
    } else {
        view! { <Spacer/> }
    };
    view! {
        <Column gap={9.0}>
            <Text text="Secondary window route: inspector" wrap={true}/>
            <Button key={toggle} action={toggle} label="Show window"/>
            {window}
        </Column>
    }
}
```

## 使用量

```rust
use ffcrate::{ColorRole, GlobalId, Node, WindowSpec, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let presented = use_state(|| false);
    let toggle = on_press(|e| presented.update(e, |value| !value));
    let spec = WindowSpec::new("Project inspector", "inspector", 520, 370).custom_chrome(true);

    let window = if *presented.get() {
        view! {
            <Dialog id={GlobalId::new(36)} title={spec.title} on_dismiss={toggle}>
                <Text text={format!("{} × {} · /{}", spec.width, spec.height, spec.route)}/>
            </Dialog>
        }
    } else {
        view! { <Spacer/> }
    };
    view! {
        <Column background_role={ColorRole::Surface} padding={9.0}>
            <Button key={toggle} action={toggle} label="WindowSpec preview"/>
            {window}
        </Column>
    }
}
```

## Rust API

### 主机和窗户

- [`Application`](/api/rust/ffcrate/desktop/struct.Application.html) 启动并维护本地窗口和命令.
- [`WindowSpec`](/api/rust/ffcrate/struct.WindowSpec.html) 指定窗口的路由、大小和设计。
- [`WindowCommand`](/api/rust/ffcrate/enum.WindowCommand.html) 应用程序系统命令和窗口.
- [`WindowControl`](/api/rust/ffcrate/enum.WindowControl.html) - 系统设计按钮的动作.

### 系统服务

- [`MenuBarExtra`](/api/rust/ffcrate/desktop/struct.MenuBarExtra.html) - 状态元素和弹出面板.
- [`Worker`](/api/rust/ffcrate/desktop/struct.Worker.html) - 背景周期工作.
- [`FileDialog`](/api/rust/ffcrate/struct.FileDialog.html) 文件选择系统设置.

## 限制

- 命令 AppKit 和 Win32 是由主持人执行的，地质学和配置 Scene 可以提前在 Canvas 中查看。
