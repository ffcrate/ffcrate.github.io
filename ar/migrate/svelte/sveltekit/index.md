# SvelteKit ⁇ FFCrate

الإطار: التغطية الجزئية

20,936 GitHub stars at 2026-12-04. [مصدر المؤشر](https://github.com/sveltejs/kit)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `+page, +layout, +error` | الملف - حوائز، التعرف على وتراجع |
| `load, +page.server, actions` | HTTP contract, Resource and client image |

## انقل الوظيفة

:: إزالة النفقة/الصفحة الأولى، والحمولة، والإجراءات، والمعالجة المسبقة.() وتشكل الصفحات التي تنتقل عن طريق الاتحاد الثوري للقوات المسلحة، إجراءات إلى حدود الخادم، وتوضع في حالة المشهد الفردي.

### الملفات والتصميم والخطأ

وفروا أماكن ومحتوى المخطط العام، وعينوا الخادم على المركز الصحيح لحزب نمور التاميل ومحتويات الخطأ.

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

فتح محطة  وصلة مباشرة مع بارامتر صالح وغير صحيح.

### التعبئة، والشكل، والإجراءات المتعلقة بالتمثيل

نقل حمولة SSR وعامل الشكل بشكل مستقل، في وحدة التفتيش المشتركة، التعامل بشكل صريح مع المسائل المعلقة والخطأ والتكرار.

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

check the form without JS and after downloading Wasm if it is part of the product.

## تحقّق من النتيجة

Compare Submit without JS and in SPA, validation errors, redirect status, and returns.

## ما يدعمه FFCrate

ولا يمكن الاستعاضة تلقائياً عن حمولة العجلات وتجهيز الخواديم.

[توثيق FFCrate](/ar/guides/web/) · [المصدر الرئيسي](https://svelte.dev/docs/kit/introduction)
