# Next.js → FFCrate

انقل عنوان URL واحدًا وحدّد البيانات التي تأتي من الخادم والإجراءات التي تعمل في المتصفح.

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `app/page.tsx, [id], layout.tsx` | `file_routes!, recognize, render_layouts` |
| `Server / Client Components, hydration` | جلسة إدارة الشؤون الإدارية، صورة الخادم |
| `use server, route.ts, cookies` | HTTP server contract and UI adapter |
| `fetch cache, revalidateTag, router.refresh` | سياسة صريحة للتخزين المؤقت وإبطاله |
| `output: export, middleware, redirects` | Export of FFCrate and HTTP routing |

## انقل الوظيفة

حرّكْ شاشةَ واحدة إلى نفس البياناتِ.

### الملفات والديناميات والعيون

Keep the public route and pass the matched id into the page. Both views render the same heading from that parameter.

```tsx
export default async function OrderPage(
  { params }: { params: Promise<{ id: string }> },
) {
  const { id } = await params;
  return <h1>Order {id}</h1>;
}
```

`route_title.rs`

```rust
fn order_page(id: &str) -> ffcrate::Node {
    ffcrate::view! { <Heading level={1} text={format!("Order {id}")}/> }
}
```

**التحقّق من التغييرات**

Open /orders/42 with the route registered. Verify the heading Order 42 and separately check the host's missing-route response.

### SSR, Customer Boundaries and Hydration

حركوا المبنى النموذجي HTML وأعطيوا العميل نفس الطلقة العامة. Wasm.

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

Compare header and data before JS and after hydration, including shielding.

[مرجع المثال](/ar/libraries/web/)

### أعمال الموظفين ومعالجي الطرق

(د) تطويع الخواديم، وجلسات وإذن على الخادم، وتعامل مع حالة شركة HTTP وخطأ الطلب، ونقل الصورة بأمان إلى شركة SSR.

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

check 401, 403, record conflict and reopen route.

### المشاهدات والمراجعة والمنفعة

سجّل المفاتيح والأحداث التي تحدّث بيانات الخادم وواجهة المتصفح. تجاهل الردود القديمة وأبطل ذاكرة الخادم المؤقتة صراحةً.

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

After recording, update only the desired order and test for a late response.

### Statics, SPA and release

محتوى ثابت منفصل، بيانات المستخدمين، وكلاء المحترفين، انقذوا إعادة التوجيه ورموز الوضع حيث يخدمهم الخادم.

**التحقّق من التغييرات**

أطفئ الشبكة بعد زيارتك الأولى وتفقد الصفحات العامة المتفق عليها

[مرجع المثال](/ar/libraries/web/)

143,948 GitHub stars at 2026-12-04. [مصدر المؤشر](https://github.com/vercel/next.js)

## مقارنة مع FFCrate

### HTML and the client scene

#### `Next.js`

Next.js يجمع الخادم وعناصر العملاء حول الطرق والمخططات التطبيقية.

[توثيق المشروع](https://nextjs.org/docs/app/getting-started/server-and-client-components)

#### FFCrate

FFCrate استخدام واحد Rust-مشهد نموذجي لخادم HTML والزبونة DOM، ويمكن رفع نفس الشاشة في مضيف محلي مع مكيف منفصل لحزب نمور التاميل.

[توثيق FFCrate](/ar/guides/web/)

### إعداد المصنوعات الفنية على شبكة الإنترنت

#### `Next.js`

Next.js يدعم قواعد تصدير الطرق الثابتة وجمعية الممتلكات.

[توثيق المشروع](https://nextjs.org/docs/app/guides/static-exports)

#### FFCrate

FFCratepacks static routes, Wasm, Assets and Service Worker, and for a simple project, they can be hosted on static hosting.

[توثيق FFCrate](/ar/libraries/web/)

## سجّل السلوك الأصلي

Invent App/Pages Router, RSC, Server Actions, Cookies, ISR and middleware. Set headers and HTML for one public URL.

## انقل الواجهة

تشغيل URL المختار من خلال الخادم/الخدمة إلى FFCrate SSR page, move the shared components to Scene. The state first render is obtained through the same contract that powers Wasm.

## البيانات والمضيف

(ب) ترك أعمال الموظفين، وإعادة التأهيل، وتجهيز الدورات، ومفاتيح API في طبقة الخادم، والمعالجة المسبقة صراحة، والتصدير الثابتة، وحدود البيانات الشخصية.

## قارن النسختين

Compare status and headers, direct URL open without JS, hydration, authorization redirect, and offline mode for public resources only.

[توثيق المشروع](https://nextjs.org/docs/app/guides/migrating)

## المكتبات والأدوات

- [بلاي رايت](/ar/migrate/nextjs/playwright/index.md)
- [Tailwind CSS](/ar/migrate/nextjs/tailwind/index.md)
- [React Router](/ar/migrate/nextjs/react-router/index.md)
- [TanStack Query](/ar/migrate/nextjs/tanstack-query/index.md)
- [Zod](/ar/migrate/nextjs/zod/index.md)
- [SWR](/ar/migrate/nextjs/swr/index.md)
- [عناصر مفاعل/عمليات سيرفر](/ar/migrate/nextjs/server-components/index.md)
- [منبر فيرسيل](/ar/migrate/nextjs/vercel/index.md)
