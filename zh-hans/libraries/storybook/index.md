# Storybook

在原生宿主和浏览器中试用共享场景，调整控件参数并运行 JSX 示例。

平台 — macOS → Windows → Web.

`ffcrate-gallery-scene` 保存共享示例。`ffcrate-gallery` 在桌面打开它们，`ffcrate-web-storybook` 将它们导出为 HTML 和 Wasm。

原生调试宿主可以从 `ffcrate-gallery-live-scene` 重载场景模块，文档嵌入浏览器版本示例。

## 快速开始

macOS 或 Windows · 从根存储

```sh
cargo run --locked --offline -p ffcrate-gallery
```

从侧栏选择组件、库、页面或场景。共享示例可在浏览器和原生目录中打开。

## JSX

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

## 使用量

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
            <Button key={switch} action={switch} label={label}/>
            <View class="gap-2">{rows}</View>
        </View>
    }
}
```

## Rust API

### 目录

- [`Story`](/api/rust/ffcrate_gallery_scene/catalog/struct.Story.html) 名称,描述,平台和舞台建设功能.
- [`StoryView`](/api/rust/ffcrate_gallery_scene/catalog/struct.StoryView.html)模型,页面设置和当前主机.
- [`Availability`](/api/rust/ffcrate_gallery_scene/catalog/enum.Availability.html) 常规,本地或浏览器历史.
- [`catalog::listed`](/api/rust/ffcrate_gallery_scene/catalog/fn.listed.html) 主机中可用的故事.

### 主持人

- [`Gallery`](/api/rust/ffcrate_gallery_scene/struct.Gallery.html) - 本土目录的场景和处理者.
- [`Storybook`](/api/rust/ffcrate_web_storybook/struct.Storybook.html) - 浏览器目录场景.

## 限制

- 浏览器配置模拟设备尺寸和安全区域。请在目标平台的原生应用中验证系统功能。
