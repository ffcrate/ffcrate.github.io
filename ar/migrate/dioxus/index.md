# Dioxus ⁇ FFCrate

انقل مكوّن RSX إلى JSX في Rust. راجع الإشارات ومطابقة المسارات ودوال الخادم كلًّا على حدة.

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `rsx!, Element, Props` | `view!, Node` |
| `Signal, use_signal, use_future` | `use_state, Worklet, Resource` |
| `Routable, Navigator, Outlet` | `file_routes!, render_layouts, NavigationStack` |
| `#[server]` | `Services, Scene::view` |
| `WebView, desktop menus` | `WindowSpec, Scene, AccessibleRole` |

## انقل الوظيفة

حرّكْ شاشةَ واحدة إلى نفس البياناتِ.

### من RSX إلى JSX في Rust

Pass a title and an urgent flag. Both rows show the title and add Urgent only when the flag is true.

```rust
use dioxus::prelude::*;

#[component]
fn OrderRow(title: String, urgent: bool) -> Element {
    rsx! {
        div {
            span { "{title}" }
            if urgent { span { "Urgent" } }
        }
    }
}
```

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

Toggle the flag and keep the enclosing row identity unchanged.

### الإشارات والآثار والطلبات

غيّر `State` في المعالج بواسطة `HookEvent`. ابدأ العمل في الخلفية من المعالج أو من أثر التثبيت، وأعد النتيجة إلى الشاشة التي طلبتها.

`use_state.rs`

```rust
use ffcrate::{Node, component, view};

#[component]
fn counter() -> Node {
    let count = use_state(|| 0_u32);
    let add = on_press(|event| {
        count.update(event, |value| value.saturating_add(1));
    });
    view! { <Button action={add} label={format!("Count {}", count.get())} /> }
}
```

**التحقّق من التغييرات**

أطلِق عدّة تحديثات متتالية. غادر الشاشة أثناء الطلب وتأكّد من أنّ الاستجابة لا تغيّر شاشةً أخرى.

[مرجع المثال](/ar/libraries/hooks/#api)

### معاملات المسار محدّدة النوع والتخطيطات

أبقِ المسارات الحالية. طابِق المسار باستخدام `recognize` وحلّل معاملاته إلى أنواع Rust قبل اختيار الشاشة. أعد بناء التخطيطات المتداخلة واحفظ حالة كلّ زيارة في المكدّس.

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

افتح مسارًا بمعرّف صالح ثم مسارًا غير معروف. ارجع وتحقّق من التخطيط المتداخل والمسوّدة.

### دوالّ الخادم والعرض على الخادم

أبقِ العمل الخاص بالخادم خلف واجهة HTTP. زوّد المشهد بخدمة لها تطبيقات للعرض على الخادم وطلبات المتصفّح والاختبارات.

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

قارن الاستجابة الناجحة وخطأ الخادم على كلا العميلين. حمّل الصفحة مع تعطيل Wasm لفحص HTML الأولي.

[مرجع المثال](/ar/libraries/hooks/#api)

### نوافذ سطح المكتب والعرض الأصلي

احصر الشاشات التي تعتمد على HTML أو CSS في WebView. أعد بناءها بعروض FFCrate. اضبط النافذة الأصلية باستخدام `WindowSpec` وحدّد أدوار تسهيل الاستخدام على العقد.

`desktop.rs`

```rust
use ffcrate::{GlobalId, Node, WindowSpec, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let presented = use_state(|| false);
    let toggle = on_press(|e| presented.update(e, |value| !value));
    let spec = WindowSpec::new("Project inspector", "inspector", 520, 370).custom_chrome(true);

    let window = if *presented.get() {
        view! {
            <Dialog id={GlobalId::new(36)} title={spec.title} on_dismiss={toggle}>
                <Text text={format!("{} × {} · /{}", spec.width, spec.height, spec.route)}/>
            </Dialog>
        }
    } else {
        view! { <Spacer/> }
    };
    view! {
        <Column gap={9.0}>
            <Text text="Secondary window route: inspector" wrap={true}/>
            <Button key={toggle} action={toggle} label="Show window"/>
            {window}
        </Column>
    }
}
```

**التحقّق من التغييرات**

اختبر تغيير حجم النافذة والتركيز ومقياس العرض على macOS وWindows.

[مرجع المثال](/ar/libraries/desktop/)

40,016 GitHub stars at 2026-12-04. [مصدر المؤشر](https://github.com/DioxusLabs/dioxus)

## مقارنة مع FFCrate

### Rust markup

#### `Dioxus`

يستخدم Dioxus لغة RSX لأشجار المكوّنات والإشارات للحالة التفاعلية. تتيح أدواته المتكاملة عرض دوال خادم مكتوبة بلغة Rust.

[توثيق المشروع](https://dioxuslabs.com/learn/0.7/)

#### FFCrate

يستخدم FFCrate ‏JSX داخل view! لبناء قيم Node. استخدم Scene لدوال العرض والتحديث الصريحة، أو ComponentScene لمكوّن دالي يستخدم Hooks.

[توثيق FFCrate](/ar/libraries/macros/)

### النافذة الأصلية

#### `Dioxus`

ديوكسوس ديسبتوب يبني مكتباً للوحدة عبر الشبكة العالمية

[توثيق المشروع](https://dioxuslabs.com/learn/0.7/guides/platforms/desktop/)

#### FFCrate

وتضيف شركة FFCrate مضيفها الأصلي لمدينة كانفاس، والنافذة، وقيادات مكتب خدمات الرقابة الداخلية، ولا تزال إدارة عمليات حفظ السلام قائمة بذاتها على نفس الشجرة.

[توثيق FFCrate](/ar/libraries/desktop/)

## سجّل السلوك الأصلي

مقارنة بين الإشارات المتغيرة، وقراءة على أساس نوع الجنس، والكوروتين، ووثيقة APIs، ووظائف الخواديم.

## انقل الواجهة

أعد كتابة الـ (آر إس إكس) إلى المشهد أو (نود) أعط الولاية إلى مسرح الجريمة أو الخطافات FFCrateبالنسبة لقائمة مُرتبطة تُحدد مفاتيح البيانات.

## البيانات والمضيف

وظائف منفصلة لخدمة الشبكة من العميل API- ترك مشترك Rust المجال - مصادرة الرزمة للفعل FFCrate مضيف وتحقق من وحدات النظام

## قارن النسختين

تفقد الملف الذي يربط الطرق، وتخزين التركيز بعد تحريك العقد، الإطار الأول لوكالة الأمن الخاصة، وعدد المكالمات عن بعد.

[توثيق المشروع](https://dioxuslabs.com/learn/0.7/)

## المكتبات والأدوات

- [أوامر تاوري/ويفيو](/ar/migrate/dioxus/tauri/index.md)
- [بلاي رايت](/ar/migrate/dioxus/playwright/index.md)
- [wgpu](/ar/migrate/dioxus/wgpu/index.md)
- [Dioxus Fullstack](/ar/migrate/dioxus/dioxus-fullstack/index.md)
- [Dioxus Router](/ar/migrate/dioxus/dioxus-router/index.md)
