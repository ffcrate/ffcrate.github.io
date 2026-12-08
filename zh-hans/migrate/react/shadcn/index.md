# 阴影/井 FFCrate

· 部分报道

129,902 GitHub星等为2026-12-04. [指标来源](https://github.com/shadcn-ui/ui).

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `components.json, CSS variables, cva` | 主题、 色彩乐、 组件参数 |
| `Button, Dialog, DropdownMenu, Sheet` | `Button, Dialog, ContextMenu, BottomSheet` |

## 移植步骤

在您的工程中通过生成的源代码。 将设计符号带入角色, 变体到按钮/ 视频设置中。 对话框和从组件中降下 。

### 生成源和托肯

读取应用程序中的原始组件。通过 cva 计算、传递属性和您自己的 Rust 函数的变量。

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

在两个主题中比较视觉变体和功能状态.

[示例参考](/zh-hans/libraries/theme/)

### 手工更换部件

收集同一套FFCrate节点并检查处理器,第三方登记处不再读取新代码.

`bottom_sheet.rs`

```rust
use ffcrate::{GlobalId, Node, hooks::Scope, view};

fn bottom_sheet(cx: &mut Scope<'_>) -> Node {
    use ffcrate_bottom_sheet::{BottomSheet, Detent, State};
    let id = GlobalId::new(214_510);
    let sheet = BottomSheet::new(
        id,
        214_511,
        "Project filters",
        &[
            Detent::Points(175.0),
            Detent::Fraction(0.58),
            Detent::Fraction(0.94),
        ],
    );
    let state = State::load(cx.model(), cx.window(), id);
    let (size, insets) = super::geometry(cx.model(), cx.window());
    let panel = sheet.render(
        state,
        size,
        insets,
        Some(sheet.close_button("Close")),
        [view! { <Text text="Filter projects" /> }],
        None,
    );
    view! {
        <View gap={10.0}>
            <Button key={214_521} action={sheet.open_action()} label="Open sheet" />
            {panel}
        </View>
    }
}
```

**检查修改**

检查层的打开,与键盘的交互和关闭.

[示例参考](/zh-hans/components/bottom-sheet/)

## 验证结果

请检查access-date=中的日期值 (帮助) 键盘状态,两个主题的对比度以及小移动屏幕上的表格.

## FFCrate 支持的功能

包注册和自动导入UI组件是不可携带的.

[FFCrate 文档](/zh-hans/libraries/theme/) · [主要来源](https://ui.shadcn.com/docs)
