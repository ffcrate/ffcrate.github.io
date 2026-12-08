# Kotlin / Android ⁇ FFCrate

انقل شاشة Compose مع الإبقاء على ملكية الحالة المرفوعة، واختبر الرجوع وإدخال IME على Android.

## Migration examples

- [Count glasses of water](/ar/migrate/kotlin/water-counter/index.md)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `@Composable, Modifier, LazyColumn` | فيو، فرق نودي، قائمة افتراضية |
| `rememberSaveable, StateFlow, ViewModel` | use_state and external image |
| `LaunchedEffect, CoroutineScope, collectLatest` | use_effect, worklet, abolition |
| `NavController, SavedStateHandle, Intent` | مسلسل الملاحة، (ديب لينكس)، تسجيل نموذج |
| `ActivityResult, AndroidManifest, lifecycle` | `Request, Reply, BuildProperties` |
| `@Dao, RoomDatabase, Migration` | ffcrate-db and typed SQL |

## انقل الوظيفة

حرّكْ شاشةَ واحدة إلى نفس البياناتِ.

### المجمّع والمُحدّد

Receive the same short list of records with id and title. Give each row its record ID where the UI API takes a key.

```kotlin
import androidx.compose.foundation.layout.Column
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.key

data class Order(val id: Long, val title: String)

@Composable
fun Orders(orders: List<Order>) {
    Column { orders.forEach { order -> key(order.id) { Text(order.title) } } }
}
```

`order_rows.rs`

```rust
use ffcrate::{Node, view};

fn orders(rows: &[(u64, &str)]) -> Node {
    let rows = rows
        .iter()
        .map(|&(id, title)| view! { <Text key={id} text={title}/> });
    view! { <View>{rows}</View> }
}
```

**التحقّق من التغييرات**

Reorder two records with the same title and check that their identities stay distinct.

### تذكّرْ، فيو موديل

وضع مشروع مؤقت في النطاق، استعادة البيانات التي تمر من خلال النشاط الترفيهي من مصدر خارجي.

`use_sync_external_store.rs`

```rust
use ffcrate::{
    Node, component,
    hooks::{Scope, StoreSignal},
    view,
};
use std::cell::{Cell, RefCell};

thread_local! {
    static REVISION: Cell<u32> = const { Cell::new(0) };
    static LISTENER: RefCell<Option<StoreSignal>> = const { RefCell::new(None) };
}

// A single subscription for this example. Use a listener map for multiple mounts.
#[component]
fn status(cx: &mut Scope<'_>) -> Node {
    let revision = use_sync_external_store(
        (),
        |signal| {
            LISTENER.with_borrow_mut(|listener| *listener = Some(signal));
            Box::new(|| LISTENER.with_borrow_mut(|listener| *listener = None))
        },
        || REVISION.get(),
        || 0,
    );
    let refresh = on_press(|_| {
        REVISION.set(REVISION.get().saturating_add(1));
        LISTENER.with_borrow(|listener| {
            if let Some(signal) = listener {
                signal.notify();
            }
        });
    });
    view! { <Button action={refresh} label={format!("Revision {revision}")} /> }
}
```

**التحقّق من التغييرات**

Turn the screen and restore Activity separately from the route change.

[مرجع المثال](/ar/libraries/hooks/#api)

### المؤثرات والملحات

:: فصل نتيجة العملية عن دورة حياة المضيف، وترك هوية الإطلاق والرسالة المرحلية تنتمي إلى المجال المحدد.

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

ابتعد عن الشاشة وتأكد أن النتيجة المتأخرة لا تحل محل النتيجة الجديدة.

[مرجع المثال](/ar/libraries/hooks/#api)

### NavHost, Intent and Back

حرّكْ البيئاتَ و الحالةَ المُنقذةَ مِنْ السجلِ. Android مباشرة مباشرة إلى فرز الرابط و المشهد الحالي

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

تحقق من لوحة المفاتيح والناتج العادي والإطلاق البارد

[مرجع المثال](/ar/libraries/routing/)

### الفترة ودورة الحياة

:: توحيد البيانات والعملية المضيفة في أحد سيناريوهات القرار، وتحديد حالات إعادة العودة إلى العمل المعاق/المنكر/غير المدعوم والتطبيق.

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

في البداية، رفض الإذن، ثم تشغيله من خلال البيئات.

### الغرف والنسخ المحفوظة

خذ الشيمة القديمة وحرك استفسارات مكتب المدعي العام بالبرامترات وحدد بوضوح الوقت لإخطار المراقبين بعد ارتكاب الجريمة.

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

تحقق من استكمال نسخة الإنتاج بالنسخة السابقة.

598 23 غيت هوب - عينات من مركب التغليف في 2026-12-04. [مصدر المؤشر](https://github.com/android/compose-samples)

## مقارنة مع FFCrate

### الأبعاد والمكونات والشرط

#### `Kotlin / Android`

وتستخدم مركب التفريغ مواد قابلة للمضغوطة، ومزودة بالمعلومات، وبيانات عن حالة تطبيقات Android.

[توثيق المشروع](https://developer.android.com/compose)

#### FFCrate

FFCrate يَجْمعُ فيو ونود خلال Rust السمات وتطبيقها على النموذج العام Android, iOSمكتب وشبكة.

[توثيق FFCrate](/ar/libraries/layout/)

### التحديات المنهجية

#### `Kotlin / Android`

(أندرويدكس) يعمل مع (مانجر) يتعامل مع تأخر العمل مع قيود النظام

[توثيق المشروع](https://developer.android.com/develop/background-work/background-tasks/persistent)

#### FFCrate

FFCrate ويفصل عمل العملية عن المهام المقررة لمكتب خدمات الرقابة الداخلية، ويمكن أن يتلقى المشهد نتائج من خلال رسائل مطبعية، مع إبقاء النافذة منفصلة عن مدير المهمة.

[توثيق FFCrate](/ar/libraries/worklets/)

## سجّل السلوك الأصلي

النشاط الانتقائي/الاشتراك مع الدولة وملف الغرف، اضغط على الحزمة الخلفية، انقذ الدولة، وزجاجات النوافذ، واجراءات الميكانيكي.

## انقل الواجهة

يستعاض عن الرمز المركب أو الرمز XML برقم وخطاف، وتذكر أنه يمكن الحصول على صورة واضحة، وناف هوست بوجبة الملاحة، وطريق من نوعه، وترك النشاط Android دورة الحياة والخلف والتصاريح.

## البيانات والمضيف

وتتخذ المتدفقات والغرفة والعمل المانجر خطوات مستقلة من خلال أحداث مطبعية، ومهمات SQLite، والمهام المتعلقة بخدمة الجمهور، وتُحتفظ بالانبعاثات ومرشحات النوايا إلى جانب Android الملزمة.

## قارن النسختين

افحص الزوايا، بداية باردة من خلال النوايا، IME، تجهيز الموت، الحصول على وظيفة خلفية، وتكلم باك على Android.

[توثيق المشروع](https://developer.android.com/compose)

## المكتبات والأدوات

- [Retrofit/ OkHtp](/ar/migrate/kotlin/retrofit/index.md)
- [Dagger / Hilt](/ar/migrate/kotlin/hilt/index.md)
- [كاتب](/ar/migrate/kotlin/ktor/index.md)
- [Kotlin Coroutines / Flow](/ar/migrate/kotlin/kotlin-flow/index.md)
- [Coil](/ar/migrate/kotlin/coil/index.md)
- [AndroidX Media3](/ar/migrate/kotlin/media3/index.md)
- [AndroidX Navig](/ar/migrate/kotlin/jetpack-navigation/index.md)
- [AndroidX Paging](/ar/migrate/kotlin/android-paging/index.md)
- [مركبة جيب](/ar/migrate/kotlin/jetpack-compose/index.md)
- [٠٠/١٠-٠٠/١٣ جلسة مغلقة غرفة الاجتماع ٢](/ar/migrate/kotlin/room/index.md)
- [WorkManager](/ar/migrate/kotlin/workmanager/index.md)
