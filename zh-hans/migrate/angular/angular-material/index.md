# 角材料 / CDK → FFCrate

· 部分报道

25,053 GitHub → 材料和CDK恒星,位于2026-12-04. [指标来源](https://github.com/angular/components).

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `MatFormField, MatSelect, MatTable` | `Field, Select, ffcrate-table` |
| `Overlay, FocusMonitor, MatDialog` | 弹出/掌上电脑、对话框和焦点小组 |

## 移植步骤

重写构成字段、 覆盖/ 门户、 菜单、 标签和虚拟滚动。 对于 CDK 表和 DragDrop, 请检查ffcrate-table 和 ffcrate-dnd 。 在主题层中突出符号和密度 。

### 窗体字段、 选择和表格

移动标签、提示、过滤器和选择。对于表格,请将列模型和类型分开。

`select.rs`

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

**检查修改**

从键盘中选择选项并检查错误描述.

[示例参考](/zh-hans/components/select/)

### CDK 重叠, a11 和焦点

将传送门出口替换为一层边界和焦点。坐标逃逸、背景和返回触发器。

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

检查 Tab, Escape 和两个嵌入层.  中 :

[示例参考](/zh-hans/components/dialog/)

## 验证结果

在覆盖、标签/错误韧带中检查焦点和逃逸, 存储时拖放验证 。

## FFCrate 支持的功能

CDK有带有自身特质的无头原始人,每个复杂的组合都是一个单独的故事.

[FFCrate 文档](/zh-hans/libraries/layers/) · [主要来源](https://material.angular.dev/)
