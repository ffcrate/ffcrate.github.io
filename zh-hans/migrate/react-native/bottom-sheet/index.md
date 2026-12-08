# Gorhom 底页 → FFCrate

· 部分报道

9,113 GitHub 星等为2026-12-04. [指标来源](https://github.com/gorhom/react-native-bottom-sheet) 恒星 恒星 2026-12-04.

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `BottomSheet, snapPoints, enableDynamicSizing` | 底盘、 层、 内容测量 |
| `BottomSheetTextInput, BottomSheetScrollView` | `KeyboardStickyView, GestureDetector` |

## 移植步骤

将坐标点、 模式背景和滚动容器移动到 ffcrate-bottom-sheet 或 Dialog 上, 用于一个简单的脚本。 明确设置拖曳所有权和键盘行为 。

### 内置图层和坐标点

描述安全区域允许的位置、最大大小和位置。将打开处存储在主屏幕模型中。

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

在两个方向中检查短和长的内容.

[示例参考](/zh-hans/components/bottom-sheet/)

### 键盘和嵌入式滚动

确定垂直滚动拖动表和键盘升降机的所有人的优先级。

`keyboard.rs`

```rust
use ffcrate::{KeyboardChatScrollView, KeyboardStickyView, Node, view};

fn conversation(messages: impl IntoIterator<Item = Node>, draft: &str) -> Node {
    KeyboardChatScrollView::new(701, messages)
        .gap(6.0)
        .with_composer(KeyboardStickyView::new(
            view! { <Field key={702} action={703} label="Message" value={draft} /> },
        ))
        .into()
}
```

**检查修改**

慢慢地拉动列表,然后用键盘打开移动面板.

## 验证结果

检查刷新,快速移动后抓拍,键盘大小调整,解析和返回 iOS和Android.

## FFCrate 支持的功能

与嵌入式手势的复杂互动以及非标准抽查点分别进行.

[FFCrate 文档](/zh-hans/api/#ffcrate-bottom-sheet) · [主要来源](https://gorhom.dev/react-native-bottom-sheet/)
