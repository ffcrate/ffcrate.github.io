# AppLink

تحقّق من URI ومرّره إلى التطبيق المسجّل لفتحه.

منابر: وصلة على شبكة الإنترنت ومعالج macOS أو Windows.

[Storybook Controls](/playground/components/app-link/) · [مثال على البناء](/playground/embed/components/app-link/)

## JSX

```rust
use ffcrate::{DeepLink, Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, link: &DeepLink) -> Node {
    view! { <AppLink link={link}><Text text="Return to the appendix"/></AppLink> }
}
```

## مثال

```rust
use ffcrate::{Align, BuiltinIcon, DeepLinks, GlobalId, IconSize, Node, component, hooks::Scope, view};

#[component]
fn app_link(cx: &mut Scope<'_>) -> Node {
    let stage = use_state(|| 0_u8);
    let open = on_press(|e| stage.set(e, 1));
    let confirm = on_press(|e| stage.set(e, 2));
    let cancel = on_press(|e| stage.set(e, 0));
    let links = DeepLinks::new("ffcrate-preview", "app", open).unwrap();
    let link = links.url("/session?state=verified").unwrap();
    let trigger = view! {
        <AppLink link={&link} key={open} action={open}>
            <Row align={Align::Center} gap={4.0}>
                <Text text="Open app"/>
                {BuiltinIcon::ExternalLink.render(IconSize::Xs)}
            </Row>
        </AppLink>
    };
    let content = match *stage.get() {
        1 => Some(view! {
            <Dialog id={GlobalId::new(36)} title="Open the application?" on_dismiss={cancel}>
                <Button key={confirm} action={confirm} label="Continued"/>
            </Dialog>
        }),
        2 => Some(view! { <Text text={format!("Received link {}", link.path())}/> }),
        _ => None,
    };
    view! {
        <View class="items-center gap-2">{trigger}{content}</View>
    }
}
```

## الطرائق

- `DeepLinks::new` (`(scheme, authority, action)`) - Creates the URI handler formation.
- `DeepLinks::url` (`&str → Option<DeepLink>`) - يشكل عنوانا من المسارات والبارامترات.
- `Node::app_link` (`&DeepLink → Node`- يسجل صلة بالمخطط المسجل في المصفح.

### العودة من البريد الالكتروني

إعداد نفس مخطط URI في حزمة التطبيق والنظام.يمكن للصفحة النهائية للدخول إزالة رابط العودة.يتم معالجة المتصفح والعمليات التشغيلية لفتح المعالج المسجل.

### الحصول على المعلمات

`DeepLinks` تحقق من المخطط، المستلم وعنوان التوليف.بعد تلقي ردود الفعل تحقق بشكل منفصل من تعريف الطريق ومعايير الجلسة.إدخال مقارنة `state` مع القيمة التي تم حفظها في التطبيق عند بدء التطبيق.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.app_link)
