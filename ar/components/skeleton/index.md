# Skeleton

احجز مكان المحتوى أثناء تحميله.

منابر - macOS, Windows and the web.

[Storybook Controls](/playground/components/skeleton/) · [مثال على البناء](/playground/embed/components/skeleton/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, loading: bool) -> Node {
    if loading {
        view! { <Skeleton width={150.0} height={18.0}/> }
    } else {
        view! { <Text text="Data uploaded"/> }
    }
}
```

## مثال

```rust
use ffcrate::{Align, Node, component, hooks::Scope, view};

#[component]
fn skeleton(cx: &mut Scope<'_>) -> Node {
    let loading = use_state(|| true);
    let toggle = on_press(|e| loading.update(e, |value| !value));
    let (content, label) = if *loading.get() {
        (
            view! {
                <Column align={Align::Start} gap={8.0}>
                    <Skeleton width={139.0}/>
                    <Skeleton width={98.0}/>
                </Column>
            },
            "Finish the charging",
        )
    } else {
        (view! { <Text text="The summary is ready"/> }, "Load again")
    };
    view! {
        <Column align={Align::Center} gap={12.0}>
            {content}
            <Button key={toggle} action={toggle} label={label}/>
        </Column>
    }
}
```

## الطرائق

- `height / width` (`f32`) - حجم الحد الأقصى للعنصر المقبل.
- `radius` (`f32`) - جولة، من أجل غطاء دائري، وضعوا باروكة وطول متساوين.

### الحفاظ على الحجم

قم بتنقل القفلات في نفس الأماكن حيث سيتم عرض العنوان والنص والصور.في المثال، قم بإيقاف تشغيل التنزيل والتحقق من كيفية تغيير القفلات حسب المحتوى.

### الرسوم المتحركة والسيمانية

الرسم الأصلي والويب يأخذ في الاعتبار تفضيل الحركة المقلدة. يمكن الإعلان عن حالة التنزيل عن طريق النص بالقرب من المنطقة.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.skeleton)
