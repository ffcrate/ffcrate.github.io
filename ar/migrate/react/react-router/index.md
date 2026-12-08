# React Router ⁇ FFCrate

المكتبة؛ يمكن نقلها

56,660 GitHub stars at 2026-12-04. [مصدر المؤشر](https://github.com/remix-run/react-router)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `createBrowserRouter, useParams, path params` | `file_routes!, recognize, Match::param` |
| `Outlet, index route, useOutletContext` | `_layout.rs, LayoutMatch, Context` |
| `loader, action, redirect, errorElement` | عقد الطريق، النتيجة، تعليق |
| `Link, useNavigate, replace, back` | Link, NavigationStack, System History |

## انقل الوظيفة

أبقِ عنوان URL ومعاملات المسار والاستعلام في جدول المسارات. حمّل البيانات بخدمة واحفظ حالة التحميل لكل شاشة في المشهد.

### الطريق، العواصف وغير مكتشفة

(ب) وضع المسار/أو الرعاة/(ه) من نظام الطلبات/الملفات وفحصها لتحويل البارامترات قبل تحميلها، وعند نقطة نهاية المصفوفة، اترك رمز الاستجابة 404 صفحات مجهولة.

```tsx
import { createBrowserRouter, useParams } from "react-router";

function Order() {
  const { id } = useParams();
  return <h1>Order {id}</h1>;
}

export const router = createBrowserRouter([
  { path: "/", element: <h1>Orders</h1> },
  { path: "/orders/:id", element: <Order /> },
  { path: "*", element: <h1>Page not found</h1> },
]);
```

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

Open /orders/1042/, /orders/no-id/ and random path.

### التصميمات والأوضاع المدمجة

وضع العنوان والسياق المشتركين في مخطط الفرع، وإنشاء فرع الفهرس بصورة منفصلة، وينبغي توفير السياق لمسرح الطفل عند إرساله.

`context.rs`

```rust
use ffcrate::{
    Node, component,
    hooks::{Context, Scope},
    view,
};

static WORKSPACE: Context<&'static str> = Context::new("example.workspace", || "Unassigned");

#[component]
fn badge(cx: &mut Scope<'_>) -> Node {
    let workspace = use_context(&WORKSPACE);
    view! { <Text text={*workspace} /> }
}

#[component]
fn page(cx: &mut Scope<'_>) -> Node {
    let personal = use_state(|| false);
    let switch = on_press(|event| personal.update(event, |value| !value));
    let workspace = if *personal.get() { "Personal" } else { "Team" };
    let badge = cx.provide_context(&WORKSPACE, workspace, |cx| cx.child("badge", badge));
    view! {
        <View class="gap-2">
            {badge}
            <Button action={switch} label="Switch workspace" />
        </View>
    }
}
```

**التحقّق من التغييرات**

Go between the child pages and check the general draft.

[مرجع المثال](/ar/libraries/hooks/#api)

### التلقيم والعمل وإعادة التوجيه

نقل الحمولة إلى (ويدغيت) جاهزة وإرسال العمل بشكل منفصل، وإعادة توجيه عودة الدولة من مضيف الشبكة.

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

check for download error, successful submission, and URL change after 303.

### Link, Transitions and Back

اختر ليحل محل السجل أو يضيف إلى كومة الطعام، فالشبكة تتطلب عنواناً وجهازاً للإسترجاع، ويحتاج السكان الأصليون إلى مفتاح نسخ.

`navigation_stack.rs`

```rust
use ffcrate::{NavigationStack, Node, component, hooks::Scope, view};

#[component]
fn navigation_stack(cx: &mut Scope<'_>) -> Node {
    let window = cx.window();
    let root = knob(cx, "navigation-stack", "start").to_owned();
    let stack_name = format!("storybook-nav:{root}");
    let next = on_press(|e| {
        NavigationStack::load(e.model, window, &stack_name, &root).push(e.model, "details");
    });
    let previous = on_press(|e| {
        NavigationStack::load(e.model, window, &stack_name, &root).pop(e.model);
    });
    let stack = NavigationStack::load(cx.model(), window, &stack_name, &root);
    stack.render(|screen| {
        if stack.can_pop() {
            view! {
                <Column gap={10.0}>
                    <Text text="Project Atlas"/>
                    <Button key={previous} action={previous} label="Back to"/>
                </Column>
            }
        } else {
            view! {
                <Column gap={10.0}>
                    <Text text={screen.route()}/>
                    <Input key={screen.key(1)} placeholder="Black before the passage"/>
                    <Button key={next} action={next} label="Opening details"/>
                </Column>
            }
        }
    })
}
```

**التحقّق من التغييرات**

بعد استبداله، لا ينبغي أن يكون هناك شاشة وسيطة في القصة.

[مرجع المثال](/ar/components/navigation-stack/)

## تحقّق من النتيجة

افتح عنوان URL المتداخل مباشرة. اختبر إعادة التوجيه والرجوع وإعادة الربط بعد التحميل.

## ما يدعمه FFCrate

توفّر مسارات الملفات وNavigationStack مطابقة المسارات وحالة كل زيارة. انقل loaders وactions من React Router إلى طبقة البيانات والخادم.

[توثيق FFCrate](/ar/libraries/routing/) · [المصدر الرئيسي](https://reactrouter.com/start/modes)
