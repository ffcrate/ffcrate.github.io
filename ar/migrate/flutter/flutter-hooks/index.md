# FFCrate

المكتبة؛ التغطية الجزئية

327 نجوم جيت هوب في 2026-12-04 [مصدر المؤشر](https://github.com/rrousselGit/flutter_hooks)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `HookWidget, useState, useMemoized` | `Scope, use_state, use_memo` |
| `useEffect, useTextEditingController` | use_effect, ElementRef and cleanup |

## انقل الوظيفة

نقل الدولة/المستخدمة/المؤثرة/المستخدمة على النحو المعتزم. FFCrate واجهات منصة.

### HookWidget, use State and useMemoized

إستبدلوا مخزن طلب المكالمات باللوحات المسمّاة حسب ما إذا قمتم بتشغيل أيّ مدخلات متغيّرة

`use_memo.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn search(cx: &mut Scope<'_>) -> Node {
    let query = use_state(String::new);
    let change = on(ActionKind::Change, |event| {
        query.set(event, event.action.value.clone());
    });
    let input = query.get().clone();
    let matches = use_memo(input.clone(), || {
        let needle = input.trim().to_lowercase();
        ["Atlas", "Notebook", "Wayfinder"]
            .into_iter()
            .filter(|item| item.to_lowercase().contains(&needle))
            .collect::<Vec<_>>()
    });
    view! {
        <View class="gap-2">
            <Field action={change} label="Search projects" value={input} />
            <Text text={matches.join(", ")} />
        </View>
    }
}
```

**التحقّق من التغييرات**

أضف عقداً بصرياً جديداً وتحقق من الولاية القديمة

[مرجع المثال](/ar/libraries/hooks/#api)

### استخدام المؤثرات والتحكم والتصرف

(ب) أن يُميّز متحكم المدخلات حسب القيمة الميدانية والقيادات الضامنة للمضيف، وأن يربط عملية تنظيف الاشتراكات الخارجية حيز النفاذ.

`use_element_ref.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn form(cx: &mut Scope<'_>) -> Node {
    let field = use_element_ref();
    let focus = on_press(|event| {
        field.focus(event.commands);
        field.select_all(event.commands);
    });
    view! {
        <View class="gap-2">
            <Input reference={field} placeholder="Order code" />
            <Button action={focus} label="Select code" />
        </View>
    }
}
```

**التحقّق من التغييرات**

تحقق من التركيز ولا اشتراك بعد المغادرة

[مرجع المثال](/ar/libraries/hooks/#api)

## تحقّق من النتيجة

تحقق من تسلسل التأثيرات، والتنظيف، واستعمال التجديد بعد التفكك.

## ما يدعمه FFCrate

هذا لا يتوافق مع خطافات دارت وخطافات متحكمة جاهزة

[توثيق FFCrate](/ar/libraries/hooks/) · [المصدر الرئيسي](https://pub.dev/packages/flutter_hooks)
