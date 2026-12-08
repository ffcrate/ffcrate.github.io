# 冷冻 ^ FFCrate

· 部分报道

694 GitHub 星等为2026-12-04. [指标来源](https://github.com/iced-rs/iced_aw).

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `Modal, FloatingElement, ContextMenu` | `Dialog, Popup, Portal` |
| `NumberInput, SelectionList, Tabs` | 字段、 选择、 标签模式 |

## 移植步骤

拆卸所用的标签、 日期拾取器和卡片。 比较带有 FFCrate 组件的设置和事件, 以及带有语义角色的常见设计选项 。

### 模块和下沉元素

降低可见度、 锁定和关闭到一个明确的模型。 当您移动编辑器时, 请保存 GlobalId 。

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

在另一个面板上打开并检查焦点返回.

[示例参考](/zh-hans/components/dialog/)

### 数字输入、 选择列表和标签

移动数字边界、步骤和初始状态。切换标签作为单独区域的一个动作。

`validation.rs`

```rust
use ffcrate::{ActionKind::*, Node, Semantic, component, hooks::Scope, view};

#[component]
fn amount(cx: &mut Scope<'_>) -> Node {
    let draft = use_state(String::new);
    let saved = use_state(|| 0u32);
    let value = draft.get().trim().parse::<u32>().ok().filter(|n| *n > 0);
    let edit = on(Change, |e| draft.set(e, e.action.value.clone()));
    let submit = on([Press, Submit], |e| {
        if let Some(value) = value {
            saved.set(e, value);
        }
    });
    let error = if value.is_some() {
        ""
    } else {
        "Enter a positive integer"
    };
    view! {
        <Form action={submit}>
            <Field action={edit} label="Quantity" value={draft.get()} error={error}/>
            <Button action={submit} label="Save" enabled={value.is_some()} semantic={Semantic::Submit}/>
            <Text text={format!("Saved {}", saved.get())}/>
        </Form>
    }
}
```

**检查修改**

输入允许范围以外的值,然后返回上一个标签。

## 验证结果

检查 Tab 的方向、 字段大小、 箭头所选择的日期以及模式层的关闭 。

## FFCrate 支持的功能

部件和设置不同。 分别检查选项 。

[FFCrate 文档](/zh-hans/libraries/controls/) · [主要来源](https://github.com/iced-rs/iced_aw)
