# 键盘控制器 ^ FFCrate

图书馆 · 可移动

3,769 GitHub 恒星,位于2026-12-04. [指标来源](https://github.com/kirillzyusko/react-native-keyboard-controller) (英语).

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `KeyboardStickyView, KeyboardChatScrollView` | `KeyboardStickyView, KeyboardChatScrollView` |
| `KeyboardAwareScrollView, useKeyboardHandler` | `ScrollView, KeyboardStickyView, viewport` |

## 移植步骤

在键盘StickyView上采集窗体,使用键盘ChatScrollView进行聊天。当您添加信件并限制字段生长时,保存列表主锚 。

### 粘性作曲和聊天

识别键盘补偿的唯一所有者,向稳定键发送消息和草稿.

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

Focus 下方,交互式隐藏和 doscroll检查 iOS和Android.

### 形式和复杂领域

对于键盘事件,使用主机测量,将字段生长限制在高度上。单独检查文本字段的嵌入卷轴。

`text_area.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn text_area(cx: &mut Scope<'_>) -> Node {
    let note = use_state(|| String::from("Review the layout\nCheck the item count"));
    let edit = on(ActionKind::Change, |e| {
        note.set(e, e.action.value.clone())
    });
    view! {
        <Column gap={8.0}>
            <Field key={edit} action={edit} label="Note of" multiline value={note.get().as_str()}/>
            <Text text={format!("Lines: {}", note.get().lines().count())}/>
        </Column>
    }
}
```

**检查修改**

输入窗体底部的许多行并在字段内滚动.

[示例参考](/zh-hans/components/text-area/)

## 验证结果

检查两个移动主机上的平滑升降,IME更改,交互隐藏,以及设备旋转.

## FFCrate 支持的功能

考虑特定OS和主机API版本的键盘行为.

[FFCrate 文档](/zh-hans/libraries/controls/) · [主要来源](https://kirillzyusko.github.io/react-native-keyboard-controller/)
