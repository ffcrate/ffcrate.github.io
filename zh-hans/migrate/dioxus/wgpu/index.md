# wgpu — FFCrate (英语).

库 需要适配器

18,702 GitHub星等为2026-12-04. [指标来源](https://github.com/gfx-rs/wgpu).

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `Adapter, Surface, Device, Queue` | 孤立的 GPU 适配器 |
| `RenderPass, shaders, textures` | 矢量/ 帆布、 图像、 本地后端 |

## 移植步骤

将接口与渲染过关、设备限制、WGSL和颜色区分开来。移动一个简单的 Canvas,复杂的GPU 渲染器离开您在接收应用程序中的表面。

### 设备、编码器和表面

在主机上保存对GPU的控制,场景传送命令和数据,模型不存储Surface.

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

Play调整大小,设备丢失,互换链格式改变.

### 纹理和简单效果

计算您可以用内置图形表达什么 。 将任意管道的阴影保留到专门模块中 。

`backdrop_blur.rs`

```rust
use ffcrate::{Align, Color, ImageFit, Node, component, hooks::Scope, view};

#[component]
fn backdrop_blur(cx: &mut Scope<'_>) -> Node {
    let blur = use_state(|| true);
    let toggle = on_press(|e| blur.update(e, |value| !value));
    view! {
        <Stack height={150.0}>
            <Image src="/assets/preview/press.png" fit={ImageFit::Cover}/>
            <Column align={Align::Center} padding={20.0}>
                <Column padding={10.0} radius={8.0} backdrop_blur={if *blur.get() { 12.0 } else { 0.0 }}
                        background={Color::rgba(49, 70, 93, 100)}>
                    <Button key={toggle} action={toggle} label="The background effect"/>
                </Column>
            </Column>
        </Stack>
    }
}
```

**检查修改**

比较alpha,色彩描述和帧时间.

[示例参考](/zh-hans/components/backdrop-blur/)

## 验证结果

检查上下文丢失,表面重生,DPR,α,以及目标GPU上的图形基准.

## FFCrate 支持的功能

WGSL接口和WebGPU后端均不包含在FFCrate中.

[FFCrate 文档](/zh-hans/api/#ffcrate-graphics) · [主要来源](https://wgpu.rs/)
