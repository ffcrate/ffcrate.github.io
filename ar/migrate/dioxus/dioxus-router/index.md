# ديوكسوس روتر ⁇ FFCrate

المكتبة؛ التغطية الجزئية

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `Routable, Route, Layout` | الملف - حوائز، التعرف على البارامترات وطبعها |
| `Link, use_navigator, navigation history` | `Link, NavigationStack, deep links` |

## انقل الوظيفة

Match Routable enum, outlet, and use_navigator with route files, typed arguments, and NavigationStack.

### الأنواع والطرق المحشوة والمشقة

أنقذوا شكل (يورل) ورسم الخرائط لا تعتمدوا على التوافق الكلي، تحرّكوا مُخططات مُلتوية عبر الفروع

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

تحقق 404, percent-encoded parameters and nested segment.

### Link and Navigator

قارن الوجبات الخفيفة/الوحوم، وإستعادة المصفح والعنوان، وإعطاء كلّ حالة مفتاحها الخاص.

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

تحقق من الضغط، والاستعاضة، واستعادة السجل السابق.

[مرجع المثال](/ar/libraries/routing/)

## تحقّق من النتيجة

تحقق من تصميمات التعب والخلف والربط العميق وإنقاذ البيئات

## ما يدعمه FFCrate

شجرة الدوكسوس المحشوة والكروات لا تتوافق مباشرة مع FFCrate.

[توثيق FFCrate](/ar/libraries/routing/) · [المصدر الرئيسي](https://dioxuslabs.com/learn/0.7/essentials/router/)
