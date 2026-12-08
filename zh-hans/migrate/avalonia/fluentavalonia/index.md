# 氟化亚瓦洛尼亚 → FFCrate

· 部分报道

1,630 GitHub 恒星,位于2026-12-04. [指标来源](https://github.com/amwx/FluentAvalonia) 星等为1,630 GitHub 恒星,位于2026-12-04.

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `NavigationView, ContentDialog, SettingsExpander` | `NavigationStack, Dialog, Disclosure` |
| `FluentAvaloniaTheme, SymbolIcon` | 彩色调值和键入图标 |

## 移植步骤

Match Navigation View, title, InfoBar 和 Fluent 主题带有 View, NavigationStack, Toast 和自定义的帽子. 保存状态和团队角色.

### 导航视频、 内容数字和设置

移动标题、您披露的内容及其状态,并独立存储导航和模式层。

`disclosure.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn disclosure(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let toggle = on_press(|event| open.update(event, |value| !value));
    let panel = cx.action("panel");
    view! {
        <Disclosure key={toggle} panel={panel} action={toggle} label="More filters" open={*open.get()}>
            <Text text="Review the selected filters." wrap={true} />
        </Disclosure>
    }
}
```

**检查修改**

打开设置,更改标签并返回.

[示例参考](/zh-hans/components/disclosure/)

### 主题和图标

匹配主题模式和图标变体。 请检查总体对比度和语义交易名称 。

`theme.rs`

```rust
use ffcrate::{ColorRole, Node, Theme, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let dark = use_state(|| false);
    let toggle = on_press(|e| dark.update(e, |value| !value));
    let theme = if *dark.get() {
        Theme::Dark
    } else {
        Theme::Light
    };

    view! {
        <Column theme={theme} padding={15.0} gap={9.0} radius={10.0}
                background_role={ColorRole::Surface}>
            <Text text="Project ready" color_role={ColorRole::Positive}/>
            <Button key={toggle} action={toggle} label="Switch panel theme"/>
        </Column>
    }
}
```

**检查修改**

用活动上下文菜单检查主题.

[示例参考](/zh-hans/libraries/theme/)

## 验证结果

请检查date=中的日期值 (帮助) 导航披露和系统缩放,返回焦点和两个主机的主题.

## FFCrate 支持的功能

使用 FFCrate 主题作为共同的界面,并自定义您自己的视觉设置为正确的平台.

[FFCrate 文档](/zh-hans/libraries/controls/) · [主要来源](https://github.com/amwx/FluentAvalonia)
