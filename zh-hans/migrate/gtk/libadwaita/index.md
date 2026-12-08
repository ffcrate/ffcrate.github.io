# 自由(Libadwaita) ∗ FFCrate

· 部分报道

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `AdwPreferencesPage, AdwNavigationView, AlertDialog` | `View, NavigationStack, Dialog` |
| `AdwStyleManager, color-scheme` | 色彩夹、主题和主机模式 |

## 移植步骤

传输首选项行,导航分割和离线状态以输入控件和适应视图。保存通常的主题更改和键盘快捷键 。

### 小组讨论和对话

将设置转换为分区并保持键盘的顺序。对于适应性堆栈,请测量工作窗口的大小。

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

从设置和逃逸中检查回来确认.

[示例参考](/zh-hans/components/dialog/)

### 议题和制度优惠

传输符和状态语义. 系统偏好在主机级别上应用,在树上应用本地变异.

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

在开放对话框中更改话题.

[示例参考](/zh-hans/libraries/theme/)

## 验证结果

请检查archive-date=中的日期值 (帮助) 窄宽的窗口,从细节和焦点辅助技术返回.

## FFCrate 支持的功能

GNOME外观和特定的libadwaita部件需要自己的设计或GTK保存.

[FFCrate 文档](/zh-hans/libraries/controls/) · [主要来源](https://gnome.pages.gitlab.gnome.org/libadwaita/doc/main/)
