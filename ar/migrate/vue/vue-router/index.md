# Vue Router ⁇ FFCrate

المكتبة؛ يمكن نقلها

715 4 نجوماً من طراز GitHub ; Vue Router 4 at 2026-12-04. [مصدر المؤشر](https://github.com/vuejs/router)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `createRouter, path, useRoute` | `file_routes!, recognize` |
| `RouterView, beforeEach, KeepAlive` | `LayoutMatch, NavigationStack, guard` |

## انقل الوظيفة

قام بسرقة مسارات مسمّاة، منافذ مطوّرة، وبارامترات إلى طاولة الطريق التابعة لـ (FFCrate) و(سلوت) وخزن النصوص من قبل (Each) كفحص في جهاز توجيه الطلب.

### الطرق والبارامترات

توفير خصوصية الطرق ونوع البارامترات و 404 طرق مسماة، ترتيب مهام تشكيل الوصلة.

`route_params.rs`

```rust
use ffcrate::{Node, View, file_routes, routing, view};

// index.rs exports PAGE = "orders"; orders/[id].rs exports PAGE = "order".
file_routes!("examples/migration_routes", ROUTES, &'static str);

fn screen(view: &View) -> Node {
    let title = match routing::recognize(ROUTES, &view.route) {
        Some(route) => match route
            .param("id")
            .and_then(|id| id.parse::<u64>().ok())
            .filter(|id| *id > 0)
        {
            Some(id) => format!("Order {id}"),
            None if route.route.page == "orders" => "Orders".to_owned(),
            None => "Order not found".to_owned(),
        },
        None => "Page not found".to_owned(),
    };
    view! { <Heading level={1} text={title} /> }
}
```

**التحقّق من التغييرات**

Compare static and dynamic path intersections.

### RouterView, Guards and Back

صف أي صفحة تمر بمرحلة انتقالية والتي يحجبها الشعار، أبقوا على قيد الحياة معبراً عن البيانات المثالية في الكوخ

`routing.rs`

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

**التحقّق من التغييرات**

Cancel the guard entrance and check the history.

[مرجع المثال](/ar/libraries/routing/)

## تحقّق من النتيجة

تحقق من مسار القاعدة، وتغيير البارامترات لنفس الحالة، والحراسة والتاريخ.

## ما يدعمه FFCrate

ويستعاض عن عناصر تحميل المركبات ومراقبتها بإدارة الهوية على الشاشة في موقع الملاحة.

[توثيق FFCrate](/ar/libraries/routing/) · [المصدر الرئيسي](https://router.vuejs.org/guide/)
