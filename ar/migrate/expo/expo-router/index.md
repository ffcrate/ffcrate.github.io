# Expo Router ⁇ FFCrate

المكتبة؛ التغطية الجزئية

:: 432 051 12 نانوغرام من الطرازات؛ تنزيلات من الموجات المسعورة للفترة 2026-11-26 - 2026-12-02. [مصدر المؤشر](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-router)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `app, _layout.tsx, [id].tsx` | `file_routes!, LayoutMatch, recognize` |
| `router.push, router.replace, Tabs` | مسلسل الملاحة ونموذج تاب |
| `Stack.Protected, Link, initialRouteName` | الأعماق والتحقق من الطرق |

## انقل الوظيفة

برمجيات/عمليات رياضية، تسمى المخططات، الأجزاء الدينامية، الأحزمة والطرق الآمنة، تمرير الوصلات الخارجية من خلال الرابط العميق المسجل، والبارامترات من خلال نوع API.

### الملفات والأماكن والمخططات

انقذوا الشرائح العامة والتجهيزات، مجموعات الطريق، الصفحة الافتراضية، والهوية المطبوعة متطابقة بشكل صريح.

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

A direct URL opens the desired content and shell.

### حالات الانتقال والتسلسل والعودة

اختيار متى يخلق سجلاً جديداً ومتى يُستبدل أعلى واحد، كل شريط له مركزه كثيف.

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

When back after replace, check the absence of the previous page.

[مرجع المثال](/ar/libraries/routing/)

### طرق محمية وشظايا

تحقق من نوع ومضمون الـ (يورل) الخارجي أبقوا الـ (يورل) على شاشة الإنتظار حتى توقعوا API إذن على الخادم

`host_command.rs`

```rust
enum Command {
    OpenOrder(u64),
    Cancel,
}

fn decode(name: &str, payload: &str) -> Option<Command> {
    match name {
        "open-order" => Some(Command::OpenOrder(payload.parse().ok()?)),
        "cancel" if payload.is_empty() => Some(Command::Cancel),
        _ => None,
    }
}
```

**التحقّق من التغييرات**

إعادة بداية باردة والعودة من المصفح المغلقة.

## تحقّق من النتيجة

تحقق من الرابط المتجه إلى الأمام، والطرق داخل التابوت، وإطلاق الإذن المفتوح، وشركة SSR من أجل اتحاد الجمهوريات أوروبية.

## ما يدعمه FFCrate

وهناك طرق بدائية، وتتفاوت مواقع السكان الأصليين، والحراس، وبعض تصميمات التصميم حسب API.

[توثيق FFCrate](/ar/libraries/routing/) · [المصدر الرئيسي](https://docs.expo.dev/router/introduction/)
