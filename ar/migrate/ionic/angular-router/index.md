# Angular Router ⁇ FFCrate

المكتبة؛ التغطية الجزئية

@angular/router downloads for 2026-11-26 — 2026-12-02. [مصدر المؤشر](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/@angular/router)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `Routes, :id, RouterOutlet` | `file_routes!, recognize, layout` |
| `canActivate, resolve, Router.navigate` | التحقق الفوري، الموارد، الانتقال |

## انقل الوظيفة

حرك شجرة الطريق، والحراس، والمصمم، والمخرج إلى طرق الطباعة والنوافذ/الإطار. وينبغي أن تعرف طبقة الترخيص الطريق المستعادة وأن تتعامل مع الملاحة عند استكمال الدورة.

### المصادرة والمنفذة المحروقة

404 - بارامترات الاستفسارات العملية كجزء من معايير المسارات من نوع &quot; يورو &quot; .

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

فتح المرفق URL مباشرة وتحقق من المخطط.

### الحرس والمصمم والمعاد توجيهه

وفر التصاريح والتنزيل الإلزامي حتى الآن جاهزاً، ولا تطبق النتيجة إلا على مركز الطرق النشط.

`suspense.rs`

```rust
use ffcrate::{Node, Resource, component, view};

#[component]
fn order(resource: &Resource<Result<String, String>>) -> Node {
    view! {
        <Suspense fallback={<Text>Loading order...</Text>}>
            {order_result(resource.read()?.as_ref())}
        </Suspense>
    }
}

fn order_result(result: &Result<String, String>) -> Node {
    result.as_ref().map_or_else(
        |error| view! { <Text class="text-danger">{error}</Text> },
        |title| view! { <Heading level={1}>{title}</Heading> },
    )
}
```

**التحقّق من التغييرات**

Cancel the pending transition and check that the previous scene has survived.

## تحقّق من النتيجة

تحقق من عملية التثبيت من أجل الشكل، إعادة تحميلها على الـ إس إس إس آر، وإعادة توجيهها بعد الدخول

## ما يدعمه FFCrate

وحدات الأحذية الآلية وحراس الـ دي آي لا يُؤدّون في Rust.

[توثيق FFCrate](/ar/libraries/routing/) · [المصدر الرئيسي](https://angular.dev/guide/routing)
