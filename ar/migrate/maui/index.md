# -NET MAUI FFCrate

انقل مسار Shell مع معاملات الصفحة والأوامر وأذونات المنصّة.

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `ContentPage, Binding, ICommand` | `Node, Scope, Action` |
| `Shell.Current.GoToAsync, QueryProperty` | `NavigationStack, Router, DeepLinks` |
| `MauiProgram.Services, INotifyPropertyChanged` | الخدمات، المخزن الخارجي |
| `Handler, Essentials, OnResume` | `system requests, host lifecycle` |

## انقل الوظيفة

حرّكْ شاشةَ واحدة إلى نفس البياناتِ.

### XAML, bindings and commands

Render the current count, increment with Add and return to zero with Reset. The actions mutate the count owned by this screen.

```xaml
<VerticalStackLayout xmlns="http://schemas.microsoft.com/dotnet/2021/maui">
  <Label Text="{Binding Count, StringFormat='Count {0}'}" />
  <Button Text="Add" Command="{Binding AddCommand}" />
  <Button Text="Reset" Command="{Binding ResetCommand}" />
</VerticalStackLayout>
```

`two_button_counter.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn counter_with_reset(cx: &mut Scope<'_>) -> Node {
    let count = use_state(|| 0u32);
    let add = on_press(|e| count.update(e, |count| count.saturating_add(1)));
    let reset = on_press(|e| count.set(e, 0));
    view! {
        <View>
            <Text text={format!("Count {}", count.get())}/>
            <Button action={add} label="Add"/>
            <Button action={reset} label="Reset"/>
        </View>
    }
}
```

**التحقّق من التغييرات**

Press Add twice, then Reset. The counter shows 2 and then 0.

### Shell, tabs and URIs

حفظ التاريخ والسيارات - تمثل الطوابق حالة الطلب ومجال الملاحة الخاص به.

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

فتح URI مباشرة وتكرار العودة من الحساب.

### DI and reported properties

(أ) تحديد نوع الميناء ومجال الحياة، وخفض عدد المكالمات العامة فيو موديل إلى الأنواع المعتادة من Rust، واستخدام صورة ثابتة للمشتركين في فيو موديل.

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

يستعاض عن الخدمة باختبار، والتحقق من وضوح الملزمة في الطبقة.

[مرجع المثال](/ar/libraries/hooks/#api)

### المناولة والتصاريح والدراجة

نقل الأساليب التي يستخدمها الطلب فقط، ولرفض العودة من خلفيته، القيام بعمليات انتقال منفصلة قابلة للملاحظة.

`system_capability.rs`

```rust
use ffcrate::system::{Operation, Reply, Request, Status};

fn capabilities(action_id: u64) -> Request {
    Request::capabilities(action_id)
}

fn result(encoded: &str, operation: Operation) -> Result<bool, String> {
    let reply = Reply::decode(encoded).ok_or("Invalid host reply")?;
    if reply.status != Status::Ready {
        return Err(reply
            .message()
            .unwrap_or("Operation unavailable")
            .to_owned());
    }
    Ok(reply.supports(operation))
}
```

**التحقّق من التغييرات**

تحقق من طلب العملية على اثنين من المضيفين والعودة من أماكن النظام.

23,319 GitHub stars at 2026-12-04. [مصدر المؤشر](https://github.com/dotnet/maui)

## مقارنة مع FFCrate

### عرض عام

#### `.NET MAUI`

(NET MAUI) تستخدم ضوابط مشتركة بين شركة XAML/C# ومتعهدي البرامج.

[توثيق المشروع](https://learn.microsoft.com/en-us/dotnet/maui/what-is-maui)

#### FFCrate

FFCrate الدعم JSX-مثل Rust (ب) علامة على (كانفاس) و(إدارة الشؤون الإدارية) - يستخدم المضيفون نظام APIs، وتُختار مجموعات البضائع وفقاً للقدرات المنشودة.

[توثيق FFCrate](/ar/libraries/core/)

### مسارات ومناسبات نظامية

#### `.NET MAUI`

وتربط شركة MAUI Shell الانتقالات بأجهزة التصوير المقطعي، والوجبات الخفيفة، واللوحات.

[توثيق المشروع](https://learn.microsoft.com/en-us/dotnet/maui/fundamentals/shell/)

#### FFCrate

وتخزن شركة الملاحة الجوية FFCrate حالة كل سجل طريق، وتمر وصلات عميقة عبر طريق من نوعه ويمكنها انتظار دخول المستعمل.

[توثيق FFCrate](/ar/libraries/routing/)

## سجّل السلوك الأصلي

:: إزالة مخططات شركة XAML، والمتعاملين، والملكية الملزمة، وطرق شيل، والخدمات المسجلة، مع إدراج الأهداف المشروطة في قائمة منفصلة.

## انقل الواجهة

نقل XAML إلى أدوار النويدات والأسلوبات: أوامر للعمل، وملزمات للدعائم الصريحة والطلقات، والشيل إلى الحزم، ويؤدّي النظام لاستضافة واجهات.

## البيانات والمضيف

(د) أن تتراجع أو تنفذ نفس عقد شركة HTTP، فيما يتعلق بالأفضليات/التخزين، وأن تتقاسم المفاتيح المشتركة، وقاعدة البيانات، والأسرار بتوقيع قواعد التحديث.

## قارن النسختين

تحقق من الدخول مع لوحة المفاتيح، تفعيل المهمة، استؤنفت، عمق الحزمة على ظهرها، وتركيب التطبيق بالنسخة السابقة.

[توثيق المشروع](https://learn.microsoft.com/en-us/dotnet/maui/what-is-maui)

## المكتبات والأدوات

- [SQLite](/ar/migrate/maui/sqlite/index.md)
- [WinUI / Windows App SDK](/ar/migrate/maui/winui/index.md)
- [SkiaSharp](/ar/migrate/maui/skia-sharp/index.md)
- [sqlite-net-pcl](/ar/migrate/maui/sqlite-net/index.md)
- [مفففام/ماوي](/ar/migrate/maui/community-toolkit/index.md)
- ["الحلقة الثانية"](/ar/migrate/maui/maui-shell/index.md)
