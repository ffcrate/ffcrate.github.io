# SolidJS ⁇ FFCrate

انقل الإشارات وقيمها المحسوبة إلى حالة المشهد. اختبر التحديثات التي تؤثّر في كل واجهة.

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `createSignal, createMemo` | `use_state, use_memo` |
| `Show, For, Index, props` | مشاهده Rust تطابق ومفاتيح ثابتة |
| `createEffect, onCleanup, createRoot` | النطاق: use_effect and cleanup |
| `createResource, Suspense, ErrorBoundary` | Resource<Result<T, E>>, Suspense в view! |
| `Solid Router, useParams, useNavigate` | `file_routes!, recognize, NavigationStack` |

## انقل الوظيفة

حرّكْ شاشةَ واحدة إلى نفس البياناتِ.

### الإشارات والمذكرات والتتبع

Store the search input. Both views filter the same three items using a trimmed, case-insensitive query.

```tsx
import { createMemo, createSignal } from "solid-js";

export function Materials() {
  const [query, setQuery] = createSignal("");
  const items = ["Paper", "Ink", "Cardboard"];
  const matches = createMemo(() =>
    items.filter(item => item.toLowerCase().includes(query().trim().toLowerCase())));
  return <>
    <label>Search materials <input value={query()} onInput={e => setQuery(e.currentTarget.value)} /></label>
    <p>{matches().join(", ")}</p>
  </>;
}
```

`materials.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn materials(cx: &mut Scope<'_>) -> Node {
    let query = use_state(String::new);
    let edit = on(ActionKind::Change, |e| query.set(e, e.action.value.clone()));
    let filter = query.get().trim().to_lowercase();
    let found = ["Paper", "Ink", "Cardboard"]
        .into_iter()
        .filter(|item| item.to_lowercase().contains(&filter))
        .collect::<Vec<_>>()
        .join(", ");
    view! {
        <View>
            <Field action={edit} label="Search materials" value={query.get()}/>
            <Text text={found}/>
        </View>
    }
}
```

**التحقّق من التغييرات**

Type PA, then clear the field. Check the same matching items in both versions.

### عرض، من أجل و JSX

انفصال الملزمة للسجل عن الرقم الملزم للرقم القياسي، وعندما يتم الفرز، ينتقل العقد بعد التسجيل، لأن المفتاح مأخوذ من النموذج.

`composition.rs`

```rust
use ffcrate::{Node, view};

fn order_row(title: &str, urgent: bool) -> Node {
    view! {
        <Row class="items-center gap-2">
            <Text text={title}/>
            {if urgent { <Text text="Urgent"/> }}
        </Row>
    }
}
```

**التحقّق من التغييرات**

تحقق من الفرز مع التحرير المفتوح.

### Effects, Root Scale and Cleanup

اجعل المعالين صريحين، وسجل الأثر بعد ارتكاب الجريمة، وربط عمر المورد بالمثال.

`use_effect.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn editor(cx: &mut Scope<'_>) -> Node {
    let field = use_element_ref();
    use_effect((), move |commands| {
        field.focus(commands);
        None
    });
    view! { <Input reference={field} placeholder="Draft" /> }
}
```

**التحقّق من التغييرات**

وعندما لا تصل الموارد وتعود إلى الظهور، يُفتح المورد تماما مرة واحدة.

[مرجع المثال](/ar/libraries/hooks/#api)

### الموارد والمرتبات والأخطاء

Завершайте ресурс через Resolve. Укажите fallback в Suspense и прочитайте результат в дочернем узле.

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

تحقق من الانتظار، وجاهز وخطأ الرد على صفحة واحدة.

### الملاحة والبارامترات

وفر كل عنوان خارجي وقيم البارامات البحثية، وبالنسبة للأطفال، حافظ على منطقة السياق مستقرة.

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

Click on the link, copy the URL and open on a blank tab.

37,084 GitHub stars at 2026-12-04. [مصدر المؤشر](https://github.com/solidjs/solid)

## مقارنة مع FFCrate

### الاشتراكات والحسابات

#### `SolidJS`

التأثيرات الصلبة في قراءة الإشارات من خلال تتبع التحديثات التي تتقنها.

[توثيق المشروع](https://docs.solidjs.com/concepts/intro-to-reactivity)

#### FFCrate

FFCrate يسمح لكِ بكتابة صورة وتنضمين إلى الدولة الخارجية، والاحتفاظ بالحسابات في المذكرة، و عقد النباتات يبقى كما هو عندما تنتقلين من إدارة الشؤون الداخلية إلى البلد المضيف.

[توثيق FFCrate](/ar/libraries/hooks/)

### المحتويات المؤجلة

#### `SolidJS`

تستخدم الصلبة الموارد والاستعداد لقطع من الشجرة محشوة بشكل متزامن.

[توثيق المشروع](https://docs.solidjs.com/reference/components/suspense)

#### FFCrate

في FFCrate، سوسبنسيون يقبل الموارد المطبوعة والتعليق، يمكنك أن تخلق وتحل الانتظار من الشعار المعتاد لـ Rust

[توثيق FFCrate](/ar/libraries/hooks/)

## سجّل السلوك الأصلي

Separate browser effects and DOM accesses from data.

## انقل الواجهة

تنفيذ المكونات مع مراعاة ذلك، وضع حدود المكوّنات حول الأقسام المحدثة بشكل مستقل، واستخدام مفاتيح قائمة واضحة.

## البيانات والمضيف

سمّي الدول المحملة بسرعة و مرّر "المنحرف "سوسفينس" المُشغّل، وأعطي الدليل على قياس عدد الصدر، حيث أنّ الإستراتيجية المُحكمة مختلفة.

## قارن النسختين

استنساخ تغيير سريع في البارامترات المرجعية، والإلغاء، والتراجع، والأخطاء في الحدود المحروقة.

[توثيق المشروع](https://docs.solidjs.com/concepts/intro-to-reactivity)

## المكتبات والأدوات

- [Tailwind CSS](/ar/migrate/solidjs/tailwind/index.md)
- [Vite](/ar/migrate/solidjs/vite/index.md)
- [TanStack Query](/ar/migrate/solidjs/tanstack-query/index.md)
- [TanStack Virtual](/ar/migrate/solidjs/tanstack-virtual/index.md)
- [الخصائص الصلبة](/ar/migrate/solidjs/solid-primitives/index.md)
- [Solid Router](/ar/migrate/solidjs/solid-router/index.md)
