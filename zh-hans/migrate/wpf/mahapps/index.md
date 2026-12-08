# 马赫阿普斯. Metro FFCrate 互联网档案馆的存檔,存档日期2013-12-02.

· 部分报道

9,841颗GitHub恒星,位于2026-12-04. [指标来源](https://github.com/MahApps/MahApps.Metro)

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `ThemeManager, Accent, DynamicResource` | 主题、 颜色乐、 类 |
| `MetroWindow, FlyoutsControl, DialogCoordinator` | `TitleBar, Popup, Dialog` |

## 移植步骤

将资源字典传输到调色板和角色。 将 MetroWindow、 Flyouts 和自定义对话框选项写下来, 然后将其传输到 WindowsSpec 和 层 。

### 专题、口音和资源

移动口音和角色,检查亮度和对比度,无论系统主题如何.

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

在浅暗的主题中打开相同的面板.

[示例参考](/zh-hans/libraries/theme/)

### 大都会窗口、飞行和对话框

匹配染色体窗口和层的顺序,包括键盘和关闭.

`dialog.rs`

```rust
use ffcrate::{GlobalId, Node, component, hooks::Scope, view};

#[component]
fn dialog(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let show = on_press(|e| open.set(e, true));
    let close = on_press(|e| open.set(e, false));
    let layer = (*open.get()).then(|| {
        view! {
            <Dialog id={GlobalId::new(30)} title="Check the report?" on_dismiss={close}>
                <Button key={close} action={close} label="Done"/>
            </Dialog>
        }
    });
    view! {
        <View class="items-center">
            <Button key={show} action={show} label="Check the report" />
            {layer}
        </View>
    }
}
```

**检查修改**

从 Dialog 查看移动,最大化和返回焦点.

[示例参考](/zh-hans/components/dialog/)

## 验证结果

请检查活动主题的对比度,窗口与另一个DPI的对比度以及焦点向Flyout的过渡.

## FFCrate 支持的功能

基于平台的视觉和准确的控制形式需要定制.

[FFCrate 文档](/zh-hans/libraries/theme/) · [主要来源](https://github.com/MahApps/MahApps.Metro)
