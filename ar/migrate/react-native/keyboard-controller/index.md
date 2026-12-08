# المراقب المالي الرئيسي FFCrate

المكتبة؛ يمكن نقلها

3.769 نجوم جيت هوب في 2026-12-04 [مصدر المؤشر](https://github.com/kirillzyusko/react-native-keyboard-controller)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `KeyboardStickyView, KeyboardChatScrollView` | `KeyboardStickyView, KeyboardChatScrollView` |
| `KeyboardAwareScrollView, useKeyboardHandler` | `ScrollView, KeyboardStickyView, viewport` |

## انقل الوظيفة

اجمعي استمارة على لوحة المفاتيح (سكاي فيو) واستخدمي (كيت شات كرول) للدردشة، واحتفظي بمذيع القائمة عندما تضيفين رسائل وتحدين من النمو الميداني

### مركب و دردشة

تحديد المالك الوحيد لتعويض لوحة المفاتيح، وإرسال رسائل ومسودات إلى مفاتيح ثابتة.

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

**التحقّق من التغييرات**

Focus below, interactive hiding and doscroll check on iOS and Android.

### الاستمارة والمجالات المعقدة

بالنسبة للأحداث الرئيسية، استخدام قياسات المستضيفين، والحد من النمو الميداني إلى الارتفاع، والتحقق بشكل منفصل من الخراط الملتوية في ميدان النص.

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

**التحقّق من التغييرات**

Enter many lines at the bottom of the form and scroll inside the field.

[مرجع المثال](/ar/components/text-area/)

## تحقّق من النتيجة

تحقق من الرفع السلس لكلا المضيفين المتنقلين، وتغيير النظام الإيكولوجي الدولي، والإخفاء التفاعلي، وتناوب الأجهزة.

## ما يدعمه FFCrate

النظر في سلوك لوحة المفاتيح الخاصة بجهاز OS ونسخة مضيف API.

[توثيق FFCrate](/ar/libraries/controls/) · [المصدر الرئيسي](https://kirillzyusko.github.io/react-native-keyboard-controller/)
