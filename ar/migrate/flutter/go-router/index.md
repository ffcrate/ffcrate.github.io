# إذهبْ ثيرَ FFCrate

المكتبة؛ التغطية الجزئية

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `GoRoute, goNamed, pathParameters` | `file_routes!, Match::param` |
| `ShellRoute, StatefulShellRoute, redirect` | (لاوت ماتش)، اضغط على (تاب) |

## انقل الوظيفة

ماتش غو روت/شيل روت/إعادة توجيه، طريق وسؤال بملفات الطريق التي استلمتها وحدة التفتيش المشتركة وبوابة الأوقية، تحقق من حقيبتين مستقلتين من أجل جدولة تاب.

### درب وبارامترات

وفروا وحدة دعم البعثة ووصفوا عمليات الانتقال بأنها مهام بناء، ونظفوا المكان وتحققوا منه قبل الطلب.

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

Compare direct entry and incorrect order ID.

### القصف وإعادة التوجيه والحفظ

وصف أي كومة يتم توفيرها لكل فرع من فروع القصف، تطبيق قاعدة الإذن قبل الصلة المباشرة.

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

Switch tabs, check redirect and back.

[مرجع المثال](/ar/libraries/routing/)

## تحقّق من النتيجة

مقارنة مباشرة باليورل، تراجعوا، وفروا وجبات الطعام وأرجأوا الرابط العميق بعد قطع الأشجار.

## ما يدعمه FFCrate

وينبغي التعبير صراحة عن القصف المدمج واسترداده.

[توثيق FFCrate](/ar/libraries/routing/) · [المصدر الرئيسي](https://pub.dev/packages/go_router)
