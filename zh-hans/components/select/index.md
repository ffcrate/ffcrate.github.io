# Select

搜索分组选项并选中一项或多项，可以自定义打开控件。

平台 - macOS,Windows和网络.

[Storybook 控制器](/playground/components/select/) · [内建实例](/playground/embed/components/select/)

## JSX

```rust
use ffcrate::{ActionKind, Node, Select, SelectOption, SelectState, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, options: &[SelectOption]) -> Node {
    let key = cx.action("projects");
    let picker = Select::new(key, cx.action("choose"), "The car", options).multiple(true);
    // All event kinds use the picker's action ID.
    for kind in [ActionKind::Press, ActionKind::Change, ActionKind::ItemPress, ActionKind::Key] {
        cx.on("choose", kind, |e| {
            let mut state = SelectState::load(e.model, e.action.window, key);
            if picker.update(&mut state, e.action, e.commands) {
                state.store(e.model, e.action.window, key);
            }
        });
    }
    let state = SelectState::load(cx.model(), cx.window(), key);
    view! { <Select control={picker} state={&state}/> }
}
```

## 示例

```rust
use ffcrate::{ActionKind, Node, Select, SelectOption, SelectState, hooks::Scope, view};

fn select(cx: &mut Scope<'_>) -> Node {
    let key = cx.action("lines");
    let options = [
        SelectOption::new(1, "Design"),
        SelectOption::new(2, "Research"),
        SelectOption::new(3, "Writing"),
    ];
    let picker = Select::new(key, cx.action("choose"), "Category", &options).searchable(true);
    // The picker routes every event kind to the same action ID.
    for kind in [
        ActionKind::Press,
        ActionKind::Change,
        ActionKind::ItemPress,
        ActionKind::Key,
    ] {
        cx.on("choose", kind, |e| {
            let mut state = SelectState::load(e.model, e.action.window, key);
            if picker.update(&mut state, e.action, e.commands) {
                state.store(e.model, e.action.window, key);
            }
        });
    }
    let state = SelectState::load(cx.model(), cx.window(), key);
    view! { <Select control={picker} state={&state}/> }
}
```

## 方法

- `new`(`(key, action, label, &[SelectOption])`)——密钥,动作,签名和可用的选项.
- `multiple / searchable`(`bool`)——多个条目选择模式和过滤字段.
- `clearable / counter`(`bool`)——净化选定值和计数器.
- `popup_width / max_list_height`(`f32`)——面板的宽度及其内部列表的高度.
- `trigger / search_field / selected_content`(`impl Into<Node>`)——单个插槽的内容和一个按钮的替换.
- `render / update`(`SelectState / Action and window commands`)——选择器的状态预测和事件处理.

### 一、多种选择

给每个`SelectOption`一个永久的数字 ID. 通过`group`组合邻近选项，并将同义词添加到`keywords`并启动计算器，如果用户需要看到所选择的记录数量。

### 状态和事件

根据窗口和 Select 的键加载 `SelectState`。在 `Scene::update` 中将事件和命令队列传给 `Select::update`，再保存新状态。读取 `selected()`，用于筛选列表或保存表单。

### 按钮、搜索和行

`trigger` 设置自定义 Pressable，`search_field` 配置单行输入框，`selected_content` 替换默认按钮内容。`SelectOption::content` 和 `height` 可显示图标、标签和第二行文本。

### 键盘和空白结果

按箭头移动，选择 Enter 并关闭 Escape. 关闭的点被错过。 空搜索可以通过`empty_content`传输单独标记。

[Rust API](/api/rust/ffcrate/struct.Select.html)
