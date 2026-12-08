# Storybook → FFCrate

· 部分涂层

91,873 GitHub星等为2026-12-04. [指标来源](https://github.com/storybookjs/storybook).

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `CSF, args, decorators` | 场景、历史输入、固定 |
| `play, viewport, addons` | FFCrate 测试Kit和Storybook 由主机 |

## 移植步骤

将每个 CSF 故事移动到有可预见数据和选项的场景。使用共享的桌面和 DOM 目录,在您想要的地方写入平台脚本 。

### 故事和参数

用打入的输入替换参数,用一般场景外壳替换装饰符,并突出显示之前的装入/空/误差状态作为选项.

`storybook.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};
use ffcrate_gallery_scene::catalog::{Availability, Platform, Story};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let web = use_state(|| true);
    let switch = on_press(|e| web.update(e, |value| !value));
    let host = if *web.get() {
        Platform::Web
    } else {
        Platform::Desktop
    };
    let status = Story::new(
        90,
        "Project",
        "Project",
        "Project status",
        Availability::Shared,
        |_| Vec::new(),
    );
    let windows = Story::new(
        91,
        "Windows",
        "Windows",
        "Window controls",
        Availability::Native,
        |_| Vec::new(),
    );
    let entries = [status, windows]
        .into_iter()
        .filter(|story| story.available(host));
    let label = if *web.get() {
        "Host: Web"
    } else {
        "Host: Desktop"
    };

    let rows: Vec<_> = entries.map(|story| view! { <Text text={story.title} /> }).collect();
    view! {
        <View class="gap-2">
            <Text class="font-bold" text="Stories for the selected host" />
            <View class="gap-2">{rows}</View>
            <Button key={switch} action={switch} label={label}/>
        </View>
    }
}
```

**检查修改**

打开与错误状态的直接链接,并在本地主机上重复.

[示例参考](/zh-hans/libraries/storybook/)

### 互动、图像和平台

将脚本链接到节点或角色名称和固定大小。对于平台示例,文档支持的主机。

`preview.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};
use ffcrate_preview::{Device, Orientation};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let landscape = use_state(|| false);
    let rotate = on_press(|e| landscape.update(e, |value| !value));
    let orientation = if *landscape.get() {
        Orientation::Landscape
    } else {
        Orientation::Portrait
    };
    let viewport = Device::Ios.viewport(orientation);
    let work = viewport.content();
    let size = format!("iOS: {} × {} px", viewport.size.width, viewport.size.height);
    let area = format!("Content area: {} × {} px", work.width, work.height);

    view! {
        <Column gap={8.0}>
            <Text text={size} bold={true}/>
            <Text text={area}/>
            <Button key={rotate} action={rotate} label="Change orientation"/>
        </Column>
    }
}
```

**检查修改**

检查所主张平台上一个故事的焦点,点击和框架.

[示例参考](/zh-hans/libraries/preview/)

## 验证结果

请检查历史 URL,主题,键盘和可用性。将比较框架与主机和大小链接起来。

## FFCrate 支持的功能

JS的管制员、装潢员和加装员都不装入,而是使用历史设置和Testkit。

[FFCrate 文档](/zh-hans/libraries/storybook/) · [主要来源](https://storybook.js.org/docs/writing-stories)
