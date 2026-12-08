# Swift / SwiftUI ⁇ FFCrate

انقل حالة شاشة SwiftUI وارتباطاتها، واعزل خدمات النظام خلف مكيّفات واضحة.

## Migration examples

- [Filter favorite places](/ar/migrate/swift/favorite-places/index.md)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `View, body, ViewBuilder` | (نود) Rustحجج |
| `@State, @Binding, @Observable` | النطاق:: use_state، الإجراءات والصور |
| `@Environment, EnvironmentObject` | `Context<T>, Services` |
| `.task(id:), onDisappear, Task` | عامل، تأثير على التنظيف، النتيجة |
| `ForEach(id:), List, LazyVStack` | Stable Node Key, FlashList, VirtualRows |
| `NavigationPath, sheet, navigationDestination` | الوجبات الخفيفة والمكالمات/الخيوط |
| `UIHostingController, NSHostingView, representable` | المُتَعَدِّم ومُتطوِّرها الأصلي |
| `@Query, ModelContext, NSManagedObjectContext` | ffcrate-db, SQL, model snapshot |

## انقل الوظيفة

حرّكْ شاشةَ واحدة إلى نفس البياناتِ.

### SwiftUI View and ViewBuilder

Pass a title and an urgent flag. Both rows show the title and add Urgent only when the flag is true.

```swift
import SwiftUI

struct OrderRow: View {
    let title: String
    let urgent: Bool

    var body: some View {
        HStack {
            Text(title)
            if urgent { Text("Urgent") }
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

### الدولة، الملزمة، المراقبة

اجعل مالك القيمة المتغيّرة صريحاً، أعط الملصق الطلقة وفعل التسجيل بدلاً من التزييف، والجسم الكبير الذي لوحظ من خلال مخزن خارجي.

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

The two screens can change their filter independently.

[مرجع المثال](/ar/libraries/hooks/#api)

### البيئة والاعتماد

(ب) فصل أماكن العرض عن خدمات الطلبات، وللحفاظ على السياق المستنير، ووفر أقرب قاعدة للمقدمين، وقيمة احتياطية.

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

Compare external and internal providers when shifting shifts.

[مرجع المثال](/ar/libraries/hooks/#api)

### المهام والإلغاءات والعناصر الرئيسية

قم بإتخاذ أمر مع بطاقة تعريفية، العمل الأساسي يرسل حمولة مملوكة، معالج المشهد لا ينطبق إلا على الحدث الفعلي.

`worklets.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

// Register the worker implementation under this ID in the host.
const PROGRAM: u64 = 39_202;

#[component]
fn calculate(cx: &mut Scope<'_>) -> Node {
    let status = use_state(|| "Idle".to_owned());
    let worker = use_worklet(PROGRAM);
    let run = on_press(|event| {
        status.set(event, "Running".to_owned());
        worker.spawn(event);
        worker.run(event, "48");
    });
    let cancel = on_press(|event| worker.cancel(event));
    cx.on_worklet(&worker, |event| match event.action.kind {
        ActionKind::WorkletProgress
        | ActionKind::WorkletSucceeded
        | ActionKind::WorkletFailed => status.set(event, event.action.value.clone()),
        ActionKind::WorkletCancelled => status.set(event, "Cancelled".to_owned()),
        _ => {}
    });
    view! {
        <View class="gap-2">
            <Text text={status.get()} />
            <Row class="gap-2">
                <Button action={run} label="Calculate" />
                <Button action={cancel} label="Cancel" />
            </Row>
        </View>
    }
}
```

**التحقّق من التغييرات**

ارحل قبل انتهاء المهمة وأعيد فتح الشاشة بمدخلات أخرى

[مرجع المثال](/ar/libraries/hooks/#api)

### ForEach, List and Identity

اقتراض هويّة ميدانيّة، لتصرفاتٍ وجماعاتٍ، يصفّون السلوك ويركّزون بشكلٍ منفصل.

`flash_list.rs`

```rust
use ffcrate::{FlashItem, Node, hooks::Scope, view};

fn flash_list(_cx: &mut Scope<'_>) -> Node {
    let items = (1..=50).map(|i| FlashItem::new(i, format!("Project {i:02}"), "Design"));
    view! { <FlashList key={13} height={160.0} row_height={38.0} overscan={2} items={items}/> }
}
```

**التحقّق من التغييرات**

حرّكْ الخطوطَ، غيّرْ نوعَ الديناميكيةَ، ويَتأكّدُ مِنْ التمثالِ إلى المدخلِ الأصليِ.

[مرجع المثال](/ar/components/flash-list/)

### مجموعة مواد الملاحة وعرضها

تطابق قيم الـ "نافيجيت باث" مع سجلات الحزمة، ورقة إلى كل طبقة على حدة، استخدم بارامترات قابلة للتحقق لفك شفرة الطريق.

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

افتحي السجل و الأوراق واغلقيها بالعكس وتحققي من استرجاع المشروع

[مرجع المثال](/ar/libraries/routing/)

### UIKit, AppKit and Host

تحديد من هو المسؤول عن دورة الحياة وحجمها وإمكانية الوصول إليها، في ميدان البني، التعامل مع أوامر المشهد في حاوية، وطبع رسائل الحدود بشكل صريح.

`host_command.rs`

```rust
enum Command {
    OpenOrder(u64),
    Cancel,
}

fn decode(name: &str, payload: &str) -> Option<Command> {
    match name {
        "open-order" => Some(Command::OpenOrder(payload.parse().ok()?)),
        "cancel" if payload.is_empty() => Some(Command::Cancel),
        _ => None,
    }
}
```

**التحقّق من التغييرات**

تحقق من إدخال، والتركيز وإغلاق الشاشة المبنية عند إغلاق النافذة.

### SwiftData and Core Data

:: القيم التجارية التصديرية والربط الواضح بين الهوية من خلال صيغة مستنسخة، وبالنسبة لخطة جديدة، تحقق من الهجرة في المعاملات.

`sql.rs`

```rust
#[cfg(feature = "db")]
use ffcrate::db::{
    Connection, Error, Migration,
    query::{Column, Table},
};

#[cfg(feature = "db")]
const ORDERS: Table = Table::new("orders");
#[cfg(feature = "db")]
const ID: Column<i64> = ORDERS.column("id");
#[cfg(feature = "db")]
const TITLE: Column<String> = ORDERS.column("title");

#[cfg(feature = "db")]
fn import_order(db: &mut Connection, id: i64, title: &str) -> Result<(), Error> {
    db.migrate(&[Migration {
        version: 1,
        sql: "CREATE TABLE orders (id INTEGER PRIMARY KEY, title TEXT NOT NULL);",
    }])?;
    let update = ORDERS.update(ID.eq(id), [TITLE.set(title)]);
    let insert = ORDERS.insert([ID.set(id), TITLE.set(title)]);
    db.transaction(|db| {
        if db.apply(&update)? == 0 {
            db.apply(&insert)?;
        }
        Ok(())
    })
}

#[cfg(feature = "db")]
fn lookup(db: &mut Connection, id: i64) -> Result<Option<String>, Error> {
    let order_title = ORDERS.query().filter(ID.eq(id)).select(TITLE);
    Ok(db.fetch(&order_title)?.into_iter().next())
}
```

**التحقّق من التغييرات**

فتح نسخة من بيانات العلاقة القديمة وكرر الاستيراد.

70,664 GitHub · Swift stars at 2026-12-04. [مصدر المؤشر](https://github.com/swiftlang/swift)

## مقارنة مع FFCrate

### الوصلات البينية المشتركة لمختلف البرمجيات

#### `Swift / SwiftUI`

ويصف نظام SwiftUI التمثيلات التوضيحية ويربطها بنموذج ملاحظ على منابر آبل.

[توثيق المشروع](https://developer.apple.com/documentation/swiftui/)

#### FFCrate

FFCrate يسمح لك بإعادة استخدام شجرة ونموذج Rust على Windows، Android وفي بروزر، إنقاذ نظام آبل المكالمات في مكيف المنبر.

[توثيق FFCrate](/ar/libraries/core/)

### الحالة الانتقالية

#### `Swift / SwiftUI`

SwiftUI binds state to representation identity and provides its own navigation stack.

[توثيق المشروع](https://developer.apple.com/documentation/swiftui/navigationstack)

#### FFCrate

In FFCrate, the state of each route visit is a separate stack record, and moving the editor from GlobalId between layers saves a copy of it.

[توثيق FFCrate](/ar/libraries/routing/)

## سجّل السلوك الأصلي

مارك ستايندينغ، المراقبة، البيئة، الملاحية، سوايفتداتا، أكتبوا عندما تلغى المهمة، التي تتطلب أوامر من المحرر الرئيسي، وكيف يتم تخزين الوثيقة.

## انقل الواجهة

يرجى وصف شاشات النويدات والأحداث المشهدية، والتصوّر على كل من البيانات والإجراءات، ووضع السياق أو الـ (Services::scope) على حافة الشجرة المُلتوية، وإبقوا (UIKit/AppKit) مُلزمين على مالك السطح.

## البيانات والمضيف

(أتركوا (سويفتاى) مستحقات ومندوبين في (إكسكود-تاغيت يمرون عبر قيمكم الحدودية مع الكفاءة الواضحة

## قارن النسختين

على أيفون و macOS، إذا كان هناك حاجة للبناء على كلا النظامين، التحقق فويس أوفر، نوع ديناميك، لوحة مفاتيح، وصلة عميقة، والإلغاء عندما تغلق النافذة.

[توثيق المشروع](https://developer.apple.com/documentation/swiftui)

## المكتبات والأدوات

- [إطلاق النار](/ar/migrate/swift/alamofire/index.md)
- [SDWebImage](/ar/migrate/swift/sdwebimage/index.md)
- [كينغ فيشر](/ar/migrate/swift/kingfisher/index.md)
- [SnapKit](/ar/migrate/swift/snapkit/index.md)
- [الهيكل المركب](/ar/migrate/swift/swift-tca/index.md)
- [Swift Package Manager](/ar/migrate/swift/swift-package-manager/index.md)
- [AppKit](/ar/migrate/swift/appkit/index.md)
- [AVFoundation](/ar/migrate/swift/avfoundation/index.md)
- [Combine](/ar/migrate/swift/combine/index.md)
- [البيانات الأساسية](/ar/migrate/swift/core-data/index.md)
- [ضمانة سويفت](/ar/migrate/swift/swift-concurrency/index.md)
- [ملاحظة سويفت](/ar/migrate/swift/swift-observation/index.md)
- [SwiftData](/ar/migrate/swift/swiftdata/index.md)
- [UIKit](/ar/migrate/swift/uikit/index.md)
