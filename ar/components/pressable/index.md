# Pressable

اجعل المحتوى المخصّص يستجيب للضغط والتفعيل بلوحة المفاتيح.

منابر - macOS, Windows and the web.

[Storybook Controls](/playground/components/pressable/) · [مثال على البناء](/playground/embed/components/pressable/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let count = use_state(|| 0_u32);
    let press = on_press(|e| count.update(e, |n| n.saturating_add(1)));
    view! { <Pressable key={press} action={press} class="p-3 rounded-lg bg-control ripple">
        <Text text={format!("Press: {}", count.get())}/>
    </Pressable> }
}
```

## مثال

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn pressable(cx: &mut Scope<'_>) -> Node {
    let done = use_state(|| false);
    let confirm = on_press(|e| done.update(e, |checked| !checked));
    let note = if *done.get() {
        "Verified"
    } else {
        "Press the card."
    };
    view! {
        <Pressable key={confirm} action={confirm} class="p-3 bg-accent-soft rounded-lg ripple">
            <Text text={note}/>
        </Pressable>
    }
}
```

## الطرائق

- `action` (`u64`) - Activation by pointer or keyboard.
- `enabled` (`bool`) - ما إذا كان العقد متورطا في تجهيز الإجراءات.
- `ripple` (`Color`- لون التأثير الملح. `ripple` اختر الموضوع

### المحتوى المالك

قم بإنشاء بطاقة قابلة للنقر مع صورة واثنين من التوقيعات.إضافة اسم واضح عبر `accessible_name` إذا كان النص المرئي مفقودًا أو غير مسمى.

### الضغط والرأي

العملية `Press` في المشهد. يتم تأكيد الضغط عند إطلاق المؤشر. يأخذ الوالد المتحول التدوير البدء. بالنسبة للأحد والمرحلة الفردية اتصال GestureDetector.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.pressable)
