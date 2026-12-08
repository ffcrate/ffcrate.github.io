# Nuxt and Nitro: FFCrate

الإطار: التغطية الجزئية

190 61 جيت هوب النجوم الكمالية في 2026-12-04 [مصدر المؤشر](https://github.com/nuxt/nuxt)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `pages, layouts, route middleware` | ملف "رويز" و "ليوت ماتش" و تحقق من الدخول |
| `server/api, useFetch, runtimeConfig` | HTTP Service and SSR Data |

## انقل الوظيفة

:: صفحات/متأخرات منفصلة، وميدواير، وطرق الخادم، وحمولات الشحن، ونقل شجرة المصفوفين على حدة، ويمكن إنقاذ طرق نترو هاتيمب وخادم الحاسب خلف مثبتة من طراز API.

### الصفحات والرسومات والبرمجيات المتوسطة

تطابق الأجزاء الدينامية وتركيب السقوط نفايغيت وأذنت بالطلب على حدودها الأصلية.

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

تحقق من الدخول المباشر بدون دورة وإعادة تحميلها بعد الإذن.

### النترول والحمولة والأنواع العامة

أنقذ (نيترو) طالما لديك مستهلكين، أعطِ العميل تشكيلة عامة فقط، وردّاً على الوضع المتفق عليه.

`http_client.rs`

```rust
use std::{collections::BTreeMap, time::Duration};

struct Request {
    method: &'static str,
    path: String,
    headers: BTreeMap<&'static str, String>,
    body: Vec<u8>,
    timeout: Duration,
}

struct Response {
    status: u16,
    body: Vec<u8>,
}

#[derive(Debug, PartialEq, Eq)]
enum Error {
    Transport(String),
    Status(u16),
}

// Supply an OS or browser adapter with your request/response semantics.
trait Http {
    fn send(&self, request: Request) -> Result<Response, String>;
}

fn load_order(http: &dyn Http, id: u64, token: &str) -> Result<Vec<u8>, Error> {
    let response = http
        .send(Request {
            method: "GET",
            path: format!("/api/orders/{id}"),
            headers: BTreeMap::from([
                ("accept", "application/json".to_owned()),
                ("authorization", format!("Bearer {token}")),
            ]),
            body: Vec::new(),
            timeout: Duration::from_secs(8),
        })
        .map_err(Error::Transport)?;
    match response.status {
        200..=299 => Ok(response.body),
        status => Err(Error::Status(status)),
    }
}
```

**التحقّق من التغييرات**

Compare SSR status, body and redirect on the old and new paths.

## تحقّق من النتيجة

Compare answer without JS, SEO, redirect, TTL, front-end history, and pre-render for dynamic paths.

## ما يدعمه FFCrate

FFCrate وتتوفر الخدمات الخاصة والصادرات الثابتة، ولا يحل محل نظام خدمة البرمجيات المتوسطة والتسلسل التلقائي.

[توثيق FFCrate](/ar/guides/web/) · [المصدر الرئيسي](https://nuxt.com/docs)
