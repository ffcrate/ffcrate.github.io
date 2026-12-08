# Ionic / Capacitor ⁇ FFCrate

انقل صفحة Ionic واحدة وطابق استدعاءات إضافات Capacitor بخدمات الجهاز المدعومة.

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `ion-button, ion-input, Shadow DOM` | `Button, Field, Actions` |
| `IonRouterOutlet, ion-tabs, IonBackButton` | كومة الملاحه , الملف , ونموذج التابوت |
| `Capacitor plugins, registerPlugin` | الطلب/Reply, Platform Adapter |
| `Capacitor webDir, service worker` | FFCrate Web, Export and Offline Cash |

## انقل الوظيفة

حرّكْ شاشةَ واحدة إلى نفس البياناتِ.

### المكونات والأحداث الأيونية

Keep the same supplied draft, valid flag and action handlers. Both views display a labeled field and enable Save only for a valid draft.

```html
<ion-input label="Quantity" labelPlacement="stacked" [value]="draft"
           (ionInput)="onAmountInput($event)"></ion-input>
<ion-button [disabled]="!valid" (click)="save()">Save</ion-button>
```

`quantity_fields.rs`

```rust
use ffcrate::{Node, view};

fn quantity(draft: &str, valid: bool, edit: u64, save: u64) -> Node {
    view! {
        <View>
            <Field action={edit} label="Quantity" value={draft}/>
            <Button action={save} label="Save" enabled={valid}/>
        </View>
    }
}
```

**التحقّق من التغييرات**

Type into Quantity and toggle valid from the parent. Verify field updates and whether Save can be pressed.

### IonRouterOutlet, tabs and Back

إزالة القواعد المتعلقة بإنقاذ كومة من كل شريط وأجهزة ظهر، تفكك القوات المسلحة الثورية الأجنبية بغض النظر عن القيد.

`routing.rs`

```rust
use ffcrate::{NavigationStack, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let window = cx.window();
    let open = on_press(|e| {
        NavigationStack::load(e.model, window, "orders", "/orders/").push(e.model, "/orders/42/");
    });
    let back = on_press(|e| {
        NavigationStack::load(e.model, window, "orders", "/orders/").pop(e.model);
    });
    let stack = NavigationStack::load(cx.model(), window, "orders", "/orders/");
    let detail = stack.can_pop();
    let page = stack.current();
    let (action, caption) = if detail {
        (back, "Back to")
    } else {
        (open, "Open Project Atlas")
    };

    stack.render(|screen| {
        let input = if detail {
            view! { <Spacer/> }
        } else {
            view! { <Input key={screen.key(1)} placeholder="List draft"/> }
        };
        view! {
            <Column gap={8.0}>
                <Text text={page.route()}/>{input}
                <Button key={action} action={action} label={caption}/>
            </Column>
        }
    })
}
```

**التحقّق من التغييرات**

عودي إلى التابوت الذي فتح سابقاً وتأكدي من أن المشروع والتاريخ محميان

[مرجع المثال](/ar/libraries/routing/)

### Capacitor and Native Operations

قارن طرق المضرب إلى المضيفين المستهدفين و الأذنين، واحتفظ بجسرك كطلب للمضيف إذا لم تكن العملية موجودة في الكنيل.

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

تحقق من الإطلاق على المصفح دون البلوجين الأصلي وعلى الجهاز معه.

### PWA, web assets and offline

(ج) إصلاح القطاع الخاص، والموارد الخارجية، وتشكيلة القصف المحلي - ينبغي أن يبدأ الاختبار خارج الخط بنجاح في تركيب النسخة الصحيحة من الموارد.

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

تشغيل الصفحة الرئيسية، إعادة فتح قبالة الخط، والتحقق من الحصول على الإذن عندما تعيد الشبكة.

[مرجع المثال](/ar/libraries/web/)

:: 788 52 غيت هوب: نجوم الإطار الأيوني في 2026-12-04. [مصدر المؤشر](https://github.com/ionic-team/ionic-framework)

## مقارنة مع FFCrate

### Interface on mobile hosts

#### `Ionic / Capacitor`

تستخدم الشبكة الإلكترونية مكوناتها وأجهزة الأمن الغذائي في تطبيقات مصففة أو مهجنة.

[توثيق المشروع](https://ionicframework.com/docs)

#### FFCrate

FFCrate يُعطي المُتصفّح شجرةً مِنْ الديموقراطيّةِ، والمُضيفون المحليون a مشترك Rust مشهد لـ (كانفاس) و المدخلات المحلية والنوافذ

[توثيق FFCrate](/ar/libraries/core/)

### plug-ins

#### `Ionic / Capacitor`

(كاباستور) يعطي معلومات عن نظام (آي بي آي) عن طريق مُضيفي

[توثيق المشروع](https://capacitorjs.com/docs)

#### FFCrate

FFCrate توفير الخدمات Rust :: أنواع القرارات ووسائط الإعلام وحوادث دورة الحياة - تفحص نظم البناء البيانات المطلوبة لكل مكتب خدمات الرقابة الداخلية.

[توثيق FFCrate](/ar/api/#ffcrate-system)

## سجّل السلوك الأصلي

Unplug plugins, routing/outlet, safe area, schema URLs, and use of CSS Shadow DOM. Note which features depend on webView.

## انقل الواجهة

ضع عناصر من (إيونيك) على الفيو، الحقول، البوابات والوجبات الخفيفة، واتركوا (HTML) الخارجية في موقع (ويبفيو) عند الضرورة، وعند المقارنة، تسجيل المناطق المتأصلة، والهرب/العودة.

## البيانات والمضيف

Translate queries to the platform from JS promises to the FFCrate وحدة أو مُكيّف، فحص الحقوق والأنواع من النتائج، إنقاذ المصدر إذا كنت مهاجرة

## قارن النسختين

On iOS / Android, check the keyboard, return from the camera, Link/Intent and permissions. On the web, SSR and visibility of the shape after cleaning the cache.

[توثيق المشروع](https://ionicframework.com/docs)

## المكتبات والأدوات

- [Tailwind CSS](/ar/migrate/ionic/tailwind/index.md)
- [React Router](/ar/migrate/ionic/react-router/index.md)
- [Capacitor](/ar/migrate/ionic/capacitor/index.md)
- [@ionic/storage](/ar/migrate/ionic/ionic-storage/index.md)
- [Expo FileSystem](/ar/migrate/ionic/expo-file-system/index.md)
- [الرادار الأنجليزي](/ar/migrate/ionic/angular-router/index.md)
- [آلة تصوير تجريبية](/ar/migrate/ionic/expo-camera/index.md)
