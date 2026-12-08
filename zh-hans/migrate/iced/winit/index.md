# winit → FFCrate 单倍径

库 需要适配器

6,317 GitHub 星等为2026-12-04. [指标来源](https://github.com/rust-windowing/winit).

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `ApplicationHandler, WindowAttributes` | 应用程序、 窗口Spec、 团队 |
| `WindowEvent, ScaleFactorChanged, RedrawRequested` | 事件、ViewportSnapshot、请求更新 |

## 移植步骤

将 WindowEvent 事件、事件环路和系统窗口类型记录下来。将视图端口、指针、密钥和寿命周期翻译为应用程序/场景。对于额外的主机,您可以执行 Canvas 和传输事件。

### 事件循环和窗口属性

设置循环的单个所有者, 并按名称和模式翻译窗口 。 如果保存了 winit, 则嵌入到整个主机边界的外景 。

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

创建两个窗口并关闭一个窗口而不完成另一个窗口.

[示例参考](/zh-hans/libraries/desktop/)

### 事件、尺度因素和重点

链接调整大小, DPI 和方向到单个镜头。 修改模型或主机几何后, 重新绘制请求 。

`use_viewport.rs`

```rust
#[cfg(all(feature = "dimensions", feature = "orientation"))]
fn geometry_status(cx: &mut ffcrate::hooks::Scope<'_>) -> ffcrate::Node {
    let status = match cx.use_viewport() {
        Some(snapshot) => format!(
            "{} px · {:?} · revision {}",
            snapshot.dimensions.content().width(),
            snapshot.orientation.screen,
            snapshot.revision
        ),
        None => "Waiting for window measurement".to_owned(),
    };
    ffcrate::view! { <Text text={status} /> }
}
```

**检查修改**

将窗口移到另一个屏幕并检查文本并点击测试.

[示例参考](/zh-hans/libraries/hooks/#api)

## 验证结果

请检查close/supend/resume,DPI,剪贴板,IME输入和光标在每个OS上.

## FFCrate 支持的功能

Own FFCrate主机拥有较窄的平台矩阵.

[FFCrate 文档](/zh-hans/libraries/desktop/) · [主要来源](https://docs.rs/winit/latest/winit/)
