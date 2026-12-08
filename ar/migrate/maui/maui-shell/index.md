# -NET MAUI Shell ⁇ FFCrate

مؤشرات الأداء والمعايير؛ التغطية الجزئية

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `GoToAsync, Routing.RegisterRoute, QueryProperty` | الملف - روتس، التعرف و DTO |
| `ShellItem, ShellSection, PopAsync` | هجوم على المنطقة |

## انقل الوظيفة

أجهزة تصوير بالرنين المغناطيسي، التسلسل الهرمي للطرق، التموينات، والمفاتيح ذات مفاتيح FFCrate، نقل طريق واحد إلى مضيف قائم، وإبقاء بقية المجموعات في أكوام منفصلة.

### الطرق والاستفسارات

Reore the exact URL and the agreed parameter bag with type check. do not transfer Shell objects to Rust ABI.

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

تحقق من الدخول المباشر مع البارامترات الصحيحة والباطلة.

### الطوابق والوجبات الخفيفة والعائدات

توزيع أكوام التفاهات وفقاً للدولة، وتحديد أوامر العودة لكل عمق وحوار زمني.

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

غيّر الحساب وارجع إلى الموقف السابق

[مرجع المثال](/ar/libraries/routing/)

## تحقّق من النتيجة

تحقق من الحزمة الخلفية، الرابط المؤجل، استرداد التبويب، وطلب الاشتراك.

## ما يدعمه FFCrate

FFCrate لا يُنشئ شيل من السكان الأصليين (NET MAUI).

[توثيق FFCrate](/ar/libraries/routing/) · [المصدر الرئيسي](https://learn.microsoft.com/en-us/dotnet/maui/fundamentals/shell/)
