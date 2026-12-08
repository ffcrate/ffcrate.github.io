# eframe → FFCrate 电子帧

库 需要适配器

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `run_native, NativeOptions, eframe::App` | 桌面: 应用程序和窗口Spec |
| `Storage, App::save` | 版本图像和存储 |

## 移植步骤

使用 eframe::: App::update 在 Scene 和域结构, CreativeContext 到主机组装点。 将窗口设置和持久性密钥分开移动 。

### 启动、窗口和事件循环

将平台配置和窗口属性传输到 OS 主机。 eframe 在更新中丢弃的功能将转移到 Scene 。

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

打开并恢复窗口的风向.

[示例参考](/zh-hans/libraries/desktop/)

### eframe状态的维护

只收集自定义设置, 准备导出版本。 当打开时, 重新创建本地资源 。

`versioned_import.rs`

```rust
use std::collections::BTreeMap;

#[derive(Default, Debug, PartialEq, Eq)]
struct Preferences {
    compact: bool,
    limit: u32,
}

fn read_export(fields: &BTreeMap<String, String>) -> Result<Preferences, &'static str> {
    if fields.get("version").map(String::as_str) != Some("1") {
        return Err("unsupported export version");
    }
    Ok(Preferences {
        compact: fields
            .get("compact")
            .ok_or("missing compact")?
            .parse()
            .map_err(|_| "invalid compact flag")?,
        limit: fields
            .get("limit")
            .ok_or("missing limit")?
            .parse()
            .map_err(|_| "invalid page limit")?,
    })
}
```

**检查修改**

Open保存旧版并恢复版式.

## 验证结果

检查一下需求重排,启动时的靴子,州储蓄,以及几个窗口.

## FFCrate 支持的功能

Glow 和 wgpu eframe 模式不作为 FFCrate 的后端连接 。

[FFCrate 文档](/zh-hans/libraries/desktop/) · [主要来源](https://docs.rs/eframe/latest/eframe/)
