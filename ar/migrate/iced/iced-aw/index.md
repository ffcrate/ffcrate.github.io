# ? FFCrate

المكتبة؛ التغطية الجزئية

694 نجوم جيت هوب في 2026-12-04. [مصدر المؤشر](https://github.com/iced-rs/iced_aw)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `Modal, FloatingElement, ContextMenu` | `Dialog, Popup, Portal` |
| `NumberInput, SelectionList, Tabs` | الميدان، الانتقاء، نموذج تاب |

## انقل الوظيفة

تفكيك المقالات، وملتقط التاريخ، والبطاقات المستخدمة، مقارنة البيئات والأحداث مع مكونات FFCrate، وخيارات التصميم المشتركة بأدوار ساكنة.

### العناصر المتحركة وعناصر الانزال

قلّل من الرؤية، وأرساء وإغلاق لنموذج واضح، عندما تنقل المحرّر، أنقذ (غلايد).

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

**التحقّق من التغييرات**

Open on top of another panel and check for focus return.

[مرجع المثال](/ar/components/dialog/)

### عدد المدخلات، والانتخابات، والتبغ

حرّكْ الحدودَ، خطوةَ وولايةَ أوليةَ.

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

**التحقّق من التغييرات**

Enter the value outside the permissible range and go back to the previous tab.

## تحقّق من النتيجة

تحقق من اتجاه التاب، وحجم الحقول، واختيار التاريخ بالسهام وإغلاق طبقة الموديل.

## ما يدعمه FFCrate

النظارات والأماكن مختلفة تحقق من الخيارات بشكل منفصل

[توثيق FFCrate](/ar/libraries/controls/) · [المصدر الرئيسي](https://github.com/iced-rs/iced_aw)
