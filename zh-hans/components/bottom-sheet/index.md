# 底页

从底部打开面板，支持停靠位置、内容滚动和键盘处理。

平台 - macOS,Windows,iOS,Android和网络.

[Storybook 控制器](/playground/components/bottom-sheet/) · [内建实例](/playground/embed/components/bottom-sheet/)

使用的图书馆为ffcrate-bottom-sheet.

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, sheet: &ffcrate_bottom_sheet::BottomSheet<'_>, state: ffcrate_bottom_sheet::State, size: ffcrate::Size, insets: ffcrate::Edges) -> Node {
    let panel = sheet.render(
        state, size, insets, Some(sheet.close_button("Close")),
        [view! { <Text text="Period" /> }], None,
    );
    view! {
        <View class="gap-2">
            <Button key={1} action={sheet.open_action()} label="Filters" />
            {panel}
        </View>
    }
}
```

## 示例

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

## 方法

- `new`(`(GlobalId, u64, &str, &[Detent])`)——小组识别符,动作范围,可用名称和位置.
- `render`(`(State, Size, Edges, Option<Node>, impl IntoIterator<Item = Node>, Option<Node>)`)——收集一个带有帽子,列表和地下室的面板.
- `update`(`(&mut State, &Action, Size, Edges)`)——处理拖放并返回打字事件.
- `mode`(`Mode`)——Modal或永久可用的层.
- `dismiss_on_backdrop / dismiss_on_drag / dismiss_on_escape`(`bool`)——独立配置关闭原因.
- `sequential`(`bool`)——将刷子限制在邻居的位置.

### 小组职位

将 Detent::Points 或 Detent::Fraction 设置为升序。 状态会存储索引。 通过 snap_ to 或拖动笔的位置 。

### 键盘和滚动

面板在键盘上方,内容在固定盖和地下室之间滚动,隐藏键盘后,面板返回到所选位置.

### 套期政权和事件

Mode::Modal将焦点保留在面板内部. Mode::Persistent允许您与屏幕交互. Change::Dismissed报告它关闭了面板.

[Rust API](/api/rust/ffcrate_bottom_sheet/struct.BottomSheet.html)
