# Nuxt ⁇ FFCrate

اختر مسار Nuxt وحافظ على نمط الرسم والبيانات الأولية وعنوانه.

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `pages/[id].vue, NuxtLayout, useRoute` | `file_routes!, LayoutMatch, recognize` |
| `useAsyncData, refreshNuxtData` | الموارد، تسلسل الطلبات |
| `server/api, runtimeConfig, routeRules` | HTTP API and server formation |
| `defineNuxtPlugin, useState, route middleware` | الخدمات، النطاق، السياسة العامة المتكررة |
| `ClientOnly, payload, prerender` | دورة إدارة الشؤون الإدارية، النموذج الأولي، التراجع |

## انقل الوظيفة

حرّكْ شاشةَ واحدة إلى نفس البياناتِ.

### الصفحات والمخططات والعصابات

Keep the public route and pass the matched id into the page. Both views render the same heading from that parameter.

```vue
<script setup lang="ts">
const route = useRoute();
</script>

<template>
  <h1>Order {{ route.params.id }}</h1>
</template>
```

`route_title.rs`

```rust
fn order_page(id: &str) -> ffcrate::Node {
    ffcrate::view! { <Heading level={1} text={format!("Order {id}")}/> }
}
```

**التحقّق من التغييرات**

Open /orders/42 with the route registered. Verify the heading Order 42 and separately check the host's missing-route response.

### البيانات والبيانات ذات الصلة

تحديد البارامترات الرئيسية ولحظة الطلقة الأولية وتصرف الطلب المتكرر وخزن توقيع العملية الحالية في نموذج الشاشة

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

غيّر الإطار قبل استكمال الطلب، ثم انتظر الإجابتين.

### بيانات النترو والخدم

وترك متغيرات البيئة الداخلية في الخادم، وإرسال الإسقاط العام إلى وحدة التفتيش المشتركة.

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

تأكد من 401 وإعادة توجيه المباراة والبناء العام لا يحتوي على متغيرات الخواديم.

### البلوغات والوضع والبرمجيات المتوسطة

نقل الحقن إلى خدمات Rust المطبعة، وفصل مصدر الدولة عن الجمهورية السلوفاكية، وتحقق من الأمن في الجهة اليمنى المضيفة والخادم.

`services.rs`

```rust
use ffcrate::{Node, hooks::Scope, view};
use std::rc::Rc;

struct WorkspaceName(&'static str);

fn workspace(cx: &mut Scope<'_>) -> Node {
    let label = cx
        .use_service::<WorkspaceName>()
        .map_or("Personal", |name| name.0);
    view! { <Text text={label} /> }
}

fn project(cx: &mut Scope<'_>) -> Node {
    cx.provide_services(
        |services| services.insert(Rc::new(WorkspaceName("Design"))),
        |cx| cx.child("workspace", workspace),
    )
}
```

**التحقّق من التغييرات**

Substitute the API in the test and check the different accreditation.

[مرجع المثال](/ar/libraries/hooks/#api)

### الهضبة والتأشيرات المسبقة

تبدأ فقط مهام العملاء بعد التصعيد، وتُعدّ أرقاماً عامة مُسبقة ذات اللغة والبيانات التي سيقرأها المصفّح.

`web.rs`

```rust
use ffcrate::{ActionKind, ColorRole, Node, component, hooks::Scope, view, web::Dom};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let title = use_state(|| String::from("Design & review"));
    let change = on(ActionKind::Change, |e| {
        title.set(e, e.action.value.clone())
    });

    let page = view! { <Heading level={2} text={title.get().as_str()}/> };
    let html = Dom::new(&page).html();
    view! {
        <Column gap={10.0}>
            <Field key={change} action={change} label="Heading" value={title.get().as_str()}/>
            {page}
            <Text wrap={true} text={html} color_role={ColorRole::Secondary}/>
        </Column>
    }
}
```

**التحقّق من التغييرات**

تحقق من نفس التوقيعات قبل وبعد Wasm والانتقال المباشر عندما تكون الشبكة معاقة.

[مرجع المثال](/ar/libraries/web/)

[مصدر المؤشر](https://github.com/nuxt/nuxt)

## مقارنة مع FFCrate

### HTML and file pages

#### `Nuxt`

Nuxt links pages, layouts, and SSR loads in a single Vue ecosystem.

[توثيق المشروع](https://nuxt.com/docs)

#### FFCrate

FFCrate وصلات من النوع Rust وتولد نفس الوصلة البينية للوطن والشبكة.

[توثيق FFCrate](/ar/guides/web/)

### الانتقال بين الشاشات

#### `Nuxt`

وتحتفظ شركة نوكست بتصميم مشترك وترفع بيانات مسارها من خلال مركبتها.

[توثيق المشروع](https://nuxt.com/docs/4.x/getting-started/data-fetching)

#### FFCrate

وتخزن شركة FFCrate شاشات في كومة الملاحة وتسمح بالفصل بين نموذج نظيف وحامل أحذية ومضيف فردي.

[توثيق FFCrate](/ar/libraries/routing/)

## سجّل السلوك الأصلي

اكتب الصفحات، قواعد الطرق، نقاط نهاية (نيترو)، استخدم (آسينك داتا)، حمولة، وجهاز خدمة إعادة توجيه صفحة واحدة.

## انقل الواجهة

تطابق الصفحات إلى FFCrate مُرسل الملفات، أعطِ جهاز الـ "إتش تي إل" من FFCrate ويستضيف الممثل الخاص نفس المصدر ويخلق نفس الصورة الأولية لإدارة الشؤون الإدارية/Wasm.

## البيانات والمضيف

نقل الخادم/الخدمة إلى الخدمة أو العقد القديمين لشركة HTTP، وإنقاذ المخبأ والرؤس، وفصل المصفوفين وولاية الخادم، وتحديث البيانات ومعالجة الأخطاء.

## قارن النسختين

إجراء الاستفسارات مع البسكويت ومن دونه، مقارنة الانتقال قبل الولادة والزبائن، ولعب الحمولة الثابتة، وانتهاء صلاحية نقل الملكية.

[توثيق المشروع](https://nuxt.com/docs)

## المكتبات والأدوات

- [Tailwind CSS](/ar/migrate/nuxt/tailwind/index.md)
- [Nuxt and Nitro](/ar/migrate/nuxt/nuxt/index.md)
- [الشاهد](/ar/migrate/nuxt/vitest/index.md)
- [بانيا](/ar/migrate/nuxt/pinia/index.md)
- [Vue Router](/ar/migrate/nuxt/vue-router/index.md)
- [Vue I18n](/ar/migrate/nuxt/vue-i18n/index.md)
