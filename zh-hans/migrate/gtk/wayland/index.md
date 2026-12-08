# Wayland / Linux 桌面 FFCrate

APIs 和标准 需要添加

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `wl_surface, xdg_toplevel, configure` | 自有主机适配器, Windows / macOS 主机 |
| `wl_seat, text-input, pointer` | 事件和窗口命令之间的边界 |

## 移植步骤

确定您是否需要本地 Linux 。 当您保存之前的 GTK/ Qt/ winit 主机或使用 FFCrate Web 时, 请为新主机安装一个 API 、 剪贴板、 IME 和桌面门户 。

### 表面和配置

对于Wayland,请离开平台层,直到想要的主机出现和检查. 商定尺度,大小调整,以及表面生命周期.

`desktop.rs`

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

**检查修改**

体验混合 DPI 和全屏更改.

[示例参考](/zh-hans/libraries/desktop/)

### 投入、席位和组成

将输入事件和 IME 请求转换为场景协议。主机负责拖曳、聚焦、输入和释放表面。

`host_command.rs`

```rust
enum Command {
    OpenOrder(u64),
    Cancel,
}

fn decode(name: &str, payload: &str) -> Option<Command> {
    match name {
        "open-order" => Some(Command::OpenOrder(payload.parse().ok()?)),
        "cancel" if payload.is_empty() => Some(Command::Cancel),
        _ => None,
    }
}
```

**检查修改**

检查第二个窗口的键盘布局开关和焦点.

## 验证结果

检查分数缩放,复制,系统对话框,Wayland焦点,屏幕阅读器,以及多个窗口.

## FFCrate 支持的功能

FFCrate有本土主机macOS / Windows / iOS / Android. Linux需要单独的后端.

[FFCrate 文档](/zh-hans/libraries/desktop/) · [主要来源](https://wayland.freedesktop.org/docs/html/)
