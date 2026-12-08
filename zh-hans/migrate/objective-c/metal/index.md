# 金属 → FFCrate

APIs 和标准需要适应器

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `MTLDevice, CAMetalLayer, MTLTexture` | 渲染资源和单独的 GPU 主机 |
| `MTLRenderPipelineState, Metal shader` | 矢量/组合器或GPU适配器 |

## 移植步骤

分离资源、 渲染通道、 阴影和同步。 将基本应用程序转移给矢量/ GlView, 将自己的金属管道保存为平台表面 。

### 设备、表面和纹理

如果场景需要金属指令, 请保存本地的 Surface 拥有者。 通过清晰的命令和大小, 并将资源释放链接到主机 。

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

检查表面损耗和大小变化而不渗漏.

### 过滤器和视觉兼容性

要模糊,尝试内置效果,为您自己的遮阳器,修复输入并离开后端.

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

在正则显示和Retina显示上比较透明度和尺度.

[示例参考](/zh-hans/components/backdrop-blur/)

## 验证结果

比较框架,颜色格式,资源释放命令,并在前景/背景之间切换.

## FFCrate 支持的功能

没有常见的金属遮蔽器转换器,也没有所有主机的稳定的全GPU API.

[FFCrate 文档](/zh-hans/api/#ffcrate-graphics) · [主要来源](https://developer.apple.com/documentation/metal)
