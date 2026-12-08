# التنقّل والروابط العميقة

طابق المسارات المعرّفة بالملفات، واحتفظ بالحالة عند الرجوع، وافتح التطبيق من رابط عميق.

المنصات - macOS · Windows :: الشبكة العالمية.

يحفظ `NavigationStack` مسودة وتركيزًا وموضع تمرير لكل عنصر. يعيد الرجوع العنصر السابق بحالته.

على سطح المكتب، سجّل مخطّط URL كي يفتح النظام الرابط العميق في التطبيق. في المتصفح يطابق الموجّه المسار والمعاملات ويتعامل مع السجلّ.

## البدء السريع

macOS أو Windows · من جذور المستودع

```sh
cargo run --locked --offline -p ffcrate-gallery
```

في ترتيب الملفات، أدخل الرسم البياني، وتدور مجلات التداول، ثم انتقل بين ملخص وتفاصيل.

## JSX

```rust
use ffcrate::{NavigationStack, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let window = cx.window();
    let open = on_press(|e| {
        NavigationStack::load(e.model, window, "orders", "/orders/").push(e.model, "/orders/42/");
    });
    let back = on_press(|e| {
        NavigationStack::load(e.model, window, "orders", "/orders/").pop(e.model);
    });
    let stack = NavigationStack::load(cx.model(), window, "orders", "/orders/");
    let detail = stack.can_pop();
    let page = stack.current();
    let (action, caption) = if detail {
        (back, "Back to")
    } else {
        (open, "Open Project Atlas")
    };

    stack.render(|screen| {
        let input = if detail {
            view! { <Spacer/> }
        } else {
            view! { <Input key={screen.key(1)} placeholder="List draft"/> }
        };
        view! {
            <Column gap={8.0}>
                <Text text={page.route()}/>{input}
                <Button key={action} action={action} label={caption}/>
            </Column>
        }
    })
}
```

## Usage

```rust
use ffcrate::{NavigationStack, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let window = cx.window();
    let open = on_press(|e| {
        NavigationStack::load(e.model, window, "orders", "/orders/").push(e.model, "/orders/42/");
    });
    let back = on_press(|e| {
        NavigationStack::load(e.model, window, "orders", "/orders/").pop(e.model);
    });
    let stack = NavigationStack::load(cx.model(), window, "orders", "/orders/");
    let detail = stack.can_pop();
    let page = stack.current();
    let (action, caption) = if detail {
        (back, "Back to")
    } else {
        (open, "Open Project Atlas")
    };

    stack.render(|_| {
        view! {
            <Column gap={8.0}>
                <Text text={page.route()}/>
                <Button key={action} action={action} label={caption}/>
            </Column>
        }
    })
}
```

## Rust API

### خطوط الملفات

- [`file_routes!`](/api/rust/ffcrate/macro.file_routes.html) - أشكال الطرق في مرحلة التجميع.
- [`recognize`](/api/rust/ffcrate/routing/fn.recognize.html) يجد الطريق وبارامتراته الدينامية.
- [`Match::render_layouts`](/api/rust/ffcrate/routing/struct.Match.html#method.render_layouts) - Inserts the page in the nested Slot.
- [`Match::dispatch_layouts`](/api/rust/ffcrate/routing/struct.Match.html#method.dispatch_layouts) - يحيل العمل إلى معالجي القذيفة النشطة.

### النفايات والانتقالات

- [`NavigationStack`](/api/rust/ffcrate/struct.NavigationStack.html) يُقصّر سلسلة من الشاشات في النموذج.
- [`NavigationStack::render`](/api/rust/ffcrate/struct.NavigationStack.html#method.render) - يربط الأداء بالتسجيل الحالي للكميات.
- [`Screen::key`](/api/rust/ffcrate/struct.Screen.html#method.key) Removes the node key from the identity of a particular screen.
- [`DeepLinks`](/api/rust/ffcrate/struct.DeepLinks.html) - Analysis of the link and verification of registration of the application.

## القيود

- في المتصفح، تعمل الانتقالات في تاريخ الصفحة.لعودة من المتصفح إلى التطبيق الأصلي، تسجيل نظامك URL في حزمة نظام التشغيل.
