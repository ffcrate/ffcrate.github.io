# (أندرويدكس) الملاحة FFCrate

المكتبة؛ التغطية الجزئية

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `NavHost, composable(), navArgument` | الملف - حوائز، طريق وشيك نوع |
| `popBackStack, SavedStateHandle` | نموذج الملاحة والتجديد |

## انقل الوظيفة

إعادة كتابة المقاصد والدفوعات وإنقاذ المقبض الحكومي واستعادة النظام إلى الطرقات وسلسلة الملاحة

### NavGraph and route arguments

فتش تشكيلة الرسم البياني في مسارات الملف، ووضع المعالم وقراءتها صراحة.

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

تحقق من الوضع الالزامي و 404.

### قُمت بإنقاذ (دولت هاند) Android العودة

نقل دولة التسجيل إلى مفتاحها المثالي وفر زر المعدات وتجهيز تشغيل النظام بشكل منفصل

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

تحقق من الشاشة المستعادة بعد العودة

[مرجع المثال](/ar/libraries/routing/)

## تحقّق من النتيجة

تشغيل إعادة تشغيل، وصلة عميقة إلى الشاشة المحروقة والنظام مرة أخرى مع لوحة مفاتيح مفتوحة.

## ما يدعمه FFCrate

ويتطلب التسلسل التلقائي للخلف والتسلسل التلقائي للهدنة المنقذة التحقق ومكيّف.

[توثيق FFCrate](/ar/libraries/routing/) · [المصدر الرئيسي](https://developer.android.com/guide/navigation)
