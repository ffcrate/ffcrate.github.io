# Solid Router ⁇ FFCrate

المكتبة؛ التغطية الجزئية

1,333 GitHub stars at 2026-12-04. [مصدر المؤشر](https://github.com/solidjs/solid-router)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `Router, Route, useParams` | ملفّ - روتس! |
| `useNavigate, query, action` | عقود الموارد والانتقال ونقل التكنولوجيا |

## انقل الوظيفة

Compare the URL pattern, parameters and data hooks - Download the data separately from the tree building and fix the dependent requests on the change of the route key.

### الطريق، المظلات والتصميم

وفر الأجزاء الدينامية والتراجع، وضع مخطط عام منفصل عن الصفحات التي تحتاج إلى مسودة.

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

Open the URL directly, then change the child route.

### أنشطة الحجر والملاحة

تحقق من نتيجة المصدر المُحدّثة بمفتاح الطريق يمكنك إلغاء الطلب القديم، لكن (أو آي) ما زالت تفحص هويّة الهوية.

`query_result.rs`

```rust
#[derive(Default)]
struct Query<T> {
    active: u64,
    result: Option<Result<T, String>>,
}

impl<T> Query<T> {
    fn start(&mut self) -> u64 {
        self.active += 1;
        self.active
    }

    fn finish(&mut self, ticket: u64, result: Result<T, String>) -> bool {
        if self.active != ticket {
            return false;
        }
        self.result = Some(result);
        true
    }
}
```

**التحقّق من التغييرات**

العودة وقت التحميل.

## تحقّق من النتيجة

تحقق من عملية الانتقال المحجوبة مع الخيار، وإلغاء التحميل السابق، ووكالة الأمن الخاصة المباشرة.

## ما يدعمه FFCrate

تتبع موارد الصالة الغرامية وتحميل (سولد روتر) مسبقاً لها آثارها الذاتية

[توثيق FFCrate](/ar/libraries/routing/) · [المصدر الرئيسي](https://docs.solidjs.com/solid-router)
