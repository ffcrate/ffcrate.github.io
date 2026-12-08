# 半径 FFCrate

· 部分报道

19,779 GitHub星等为2026-12-04. [指标来源](https://github.com/radix-ui/primitives) ⁇ .

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `open/onOpenChange, Portal, asChild` | `Dialog/Popover, Layer, GlobalId` |
| `FocusScope, onEscapeKeyDown, onPointerDownOutside` | 焦点命令, 层规则 |

## 移植步骤

将管理下的打开,触发和容器转移到Dialog/Popover/Tooltip和Lyets/Portal.地图焦点,筑巢和关闭区域外.

### 控制下的开放和门户

让开口状态属于母体,用明确的触发器和门户ID取代作为Child附件.

`layers.rs`

```rust
use ffcrate::{ActionKind, Align, ColorRole, GlobalId, Layer, Node, Placement, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let draft = use_state(String::new);
    let floating = use_state(|| false);
    let move_it = on_press(|e| floating.update(e, |value| !value));
    let edit = on(ActionKind::Change, |e| {
        draft.set(e, e.action.value.clone())
    });
    let layer = (*floating.get()).then(|| Layer::anchored(move_it, Placement::Below));

    view! {
        <Column gap={9.0} align={Align::Start}>
            <Button key={move_it} action={move_it} label="Move draft"/>
            <Portal id={GlobalId::new(16)} layer={layer}>
                <Input key={edit} action={edit} width={212.0} text={draft.get().as_str()}
                       placeholder="Write a note" background_role={ColorRole::Field}
                       border_role={ColorRole::Border} radius={6.0}/>
            </Portal>
        </Column>
    }
}
```

**检查修改**

将编辑器传输到传送门和返回,保存值.

[示例参考](/zh-hans/libraries/layers/)

### 键盘、 焦点搜索和可拆卸的 Layer

写下焦点的顺序,背景封堵,以及每层用外部点击的关闭规则.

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

检查逃逸,Tab,触摸和返回焦点到原触发器.

[示例参考](/zh-hans/components/dialog/)

## 验证结果

请检查access-date=中的日期值 (帮助) Escape, 焦点返回, 重叠层, 触摸并传输一个 GlobalId 到 Portal.

## FFCrate 支持的功能

FFCrate组件部件的图案不同. AsChild DOM属性和Radix CSS选择器需要替换.

[FFCrate 文档](/zh-hans/libraries/layers/) · [主要来源](https://www.radix-ui.com/primitives/docs/overview/introduction)
