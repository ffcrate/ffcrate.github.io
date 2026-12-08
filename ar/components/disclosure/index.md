# الكشف

وسّع قسم المحتوى أو اطوه بواسطة زر ذي تسمية.

منابر - macOS, Windows, iOS, Android والشبكة

[Storybook Controls](/playground/components/disclosure/) · [مثال على البناء](/playground/embed/components/disclosure/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, content: Node) -> Node {
    let open = use_state(|| false);
    let toggle = on_press(|e| open.update(e, |value| !value));
    let panel = cx.action("panel");
    view! {
        <Disclosure key={toggle} panel={panel} action={toggle} label="Additional filters" open={*open.get()}>
            {content}
        </Disclosure>
    }
}
```

## مثال

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn disclosure(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let toggle = on_press(|event| open.update(event, |value| !value));
    let panel = cx.action("panel");
    view! {
        <Disclosure key={toggle} panel={panel} action={toggle} label="More filters" open={*open.get()}>
            <Text text="Review the selected filters." wrap={true} />
        </Disclosure>
    }
}
```

## الطرائق

- `new` (`u64, u64, u64, label, content`) - Header and bar keys, action, title and content.
- `open` (`bool`- حالة الكشف عن المعلومات.
- `duration_ms` (`u32`) - مدة الإفصاح والإغلاق والتناوب.
- `enabled` (`bool`) - Manages the availability of the header for action.

### الكشف عن البيانات وإدارتها

وقد تم تنشيط ارتفاع المحتوى ونفس الإيكون، مع تكرار التغييرات الملحة في اتجاه الوضع الحالي، ومع تفضيل النظام لتقليص الحركة، يكتمل الانتقال على الفور.

### الحالة والتركيز

سلّمْ الرأسَ المستقرَ ومفاتيح البار. `open` وفي الختام، يجري الحفاظ على حالة المحتوى، وتتوقف عناصره عن التركيز والعمل.

### اتفاق

أعطني القليل. `Disclosure` في `Accordion`مالك الدولة يختار ما إذا كان باباً أو أكثر مفتوحاً، استخدم مفاتيح منفصلة لللوحات المحورة.

[Rust API](/api/rust/ffcrate/struct.Disclosure.html)
