# Expo ⁇ FFCrate

احتفظ بأسماء المسارات وراجع إمكانات المضيف والأذونات المقابلة لكل وحدة Expo.

## Migration examples

- [Choose and preview a photo](/ar/migrate/expo/pick-photo/index.md)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `app/[id].tsx, Stack, useLocalSearchParams` | `file_routes!, LayoutMatch, NavigationStack` |
| `View, Text` | `View, Node, Scope` |
| `app.json, plugins, usePermissions` | `BuildProperties, Request::capabilities, PermissionStatus` |
| `CameraView, onBarcodeScanned` | `Camera::open, scan, close` |
| `expo-file-system, expo-sqlite, SecureStore` | `ffcrate-files, ffcrate-db, ffcrate-secrets` |
| `TaskManager, BackgroundTask` | `Worklet, native scheduler` |
| `eas.json build profile, EAS Submit` | `Cargo, BuildProperties, ffcrate-pack` |
| `EAS Update, runtimeVersion` | `ffcrate-ota, signed package` |

## انقل الوظيفة

حرّكْ شاشةَ واحدة إلى نفس البياناتِ.

### المسارات القائمة على الملفات والمعاملات والتخطيطات

Read the matched id from your route table. Both pages format positive decimal IDs in JavaScript's safe integer range.

```tsx
import { useLocalSearchParams } from "expo-router";
import { Text } from "react-native";

export default function OrderPage() {
  const { id } = useLocalSearchParams<{ id: string }>();
  const number = Number(id);
  const valid = /^\+?\d+$/.test(id) && Number.isSafeInteger(number) && number > 0;
  return <Text>{valid ? "Order " + number : "Order not found"}</Text>;
}
```

`positive_order.rs`

```rust
fn positive_order(id: &str) -> ffcrate::Node {
    let title = id
        .parse::<u64>()
        .ok()
        .filter(|n| (1..=9_007_199_254_740_991).contains(n))
        .map_or_else(|| "Order not found".into(), |id| format!("Order {id}"));
    ffcrate::view! { <Text text={title}/> }
}
```

**التحقّق من التغييرات**

Open /orders/42 and an invalid ID. Verify Order 42 and Order not found respectively.

### نقل شاشة واحدة

انقل عروض React Native وحالة الشاشة. أبقِ مسار الدخول أثناء الانتقال حتى تتمكّن من تبديل شاشة واحدة في كلّ مرة.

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

قارن النصّ والأزرار والإجراءات المتاحة على Android وiOS والويب.

### الأذونات والإعدادات الأصلية

احصر إدخالات ملف البيان والاستحقاقات ومفاتيح plist التي يضيفها كلّ ملحق إعداد. تحقّق منها في البناء الأصلي. حدّث الواجهة وفق حالة الإذن وقت التشغيل.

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

اختبر تثبيتًا جديدًا ورفض الإذن وعملية لا يدعمها المضيف. أعد طلب الإذن وافحص الواجهة.

### معاينة الكاميرا ومسح الرموز

اجعل الشاشة تملك جلسة الكاميرا وأبقِ مفتاح المعاينة ثابتًا. عالج نتيجة المسح باعتبارها إجراءً للشاشة وأغلق الجلسة عند مغادرتها.

`camera.rs`

```rust
use ffcrate::{
    media::{Barcode, BarcodeFormat, Camera, Facing},
    system::{Reply, Request},
};

fn open_preview() -> Request {
    Camera(101).open(201, Facing::Back)
}

fn scan_once() -> Request {
    Camera(101).scan(202, &[BarcodeFormat::Qr])
}

fn read_scan(reply: &Reply) -> Option<String> {
    Barcode::from_reply(reply)?
        .into_iter()
        .next()
        .map(|code| code.value)
}

fn leave_screen() -> Request {
    Camera(101).close(203)
}
```

**التحقّق من التغييرات**

امسح رمز QR. غادر الشاشة قبل اكتمال المسح الثاني وتأكّد من تحرير الكاميرا.

### الملفات وSQLite والتخزين الآمن

خطّط لنقل ملفات المستخدم وسجلّات SQLite والأسرار بطرق منفصلة. تحقّق من إصدارات المخطّط وجرّب الاستيراد قبل نقل التطبيق إلى التخزين الجديد.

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

استورد نسخةً من بيانات الإصدار السابق مرّتين. قارِن معرّفات السجلّات وتأكّد من عدم ظهور نسخ مكرّرة بعد الاستيراد الثاني.

### العمل في الخلفية وتعليق التطبيق

استخدم `Worklet` للعمل داخل التطبيق المشغّل. للتنفيذ بعد التعليق، استخدم مجدول النظام أو واجهة نقل مدعومة واحفظ حالة المهمّة.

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

ألغِ مهمة والتطبيق في المقدّمة. أرسله إلى الخلفية على كلّ نظام مدعوم وتحقّق ممّا إذا كانت العملية التي يديرها النظام تُستأنف.

[مرجع المثال](/ar/libraries/hooks/#api)

### ملفّات البناء وبرامج التثبيت

اربط كلّ ملفّ إعداد بمنصّة وهوية توقيع ومحتوى حزمة. ابنِ باستخدام Cargo ثم نفّذ تحزيم سطح المكتب أو الإرسال إلى المتجر في خطوة إصدار منفصلة.

`pack.rs`

```rust
use ffcrate::{ColorRole, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let format = use_state(|| 0_usize);
    let change = on_press(|e| format.update(e, |i| (i + 1) % 3));
    let (name, files) = [
        ("Portable", "Application and assets"),
        ("Online", "Installer and mirror URLs"),
        ("Offline", "Installer, index and signed package"),
    ][*format.get()];

    view! {
        <Column gap={8.0}>
            <Text text={name} bold={true}/>
            <Text text={files} wrap={true} color_role={ColorRole::Secondary}/>
            <Button key={change} action={change} label="Next format"/>
        </Column>
    }
}
```

**التحقّق من التغييرات**

ثبّت الحزمة غير المتّصلة بعد تعطيل الشبكة. شغّلها وقارن النسخة بالإصدار الذي اخترته.

[مرجع المثال](/ar/libraries/pack/)

### قنوات التحديث وتوقيع الحزم

انشر حزمًا موقّعة لنظامَي macOS وWindows واضبط مرايا قناة التطبيق. وزّع الشيفرة التنفيذية على الأجهزة المحمولة عبر قناة توزيع المنصّة.

`ota.rs`

```rust
use ffcrate::{ColorRole, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let checked = use_state(|| false);
    let check = on_press(|e| checked.update(e, |value| !value));
    let mirrors = [
        ("Primary", None),
        ("Mirror 1", Some([1, 3, 0])),
        ("Mirror 2", Some([1, 10, 0])),
    ];
    let installed = [1, 2, 0];
    let result = mirrors
        .iter()
        .filter_map(|(name, version)| version.filter(|v| *v > installed).map(|v| (name, v)))
        .max_by_key(|(_, version)| *version);
    let status = match result {
        Some((mirror, [major, minor, patch])) if *checked.get() => {
            format!("{major}.{minor}.{patch} · {mirror}")
        }
        _ => String::from("Installed 1.2.0"),
    };

    view! {
        <Column gap={8.0}>
            <Text text={status} color_role={ColorRole::Positive}/>
            <Text wrap={true} text="Primary source unavailable · two mirrors"/>
            <Button key={check} action={check} label="Compare versions"/>
        </Column>
    }
}
```

**التحقّق من التغييرات**

عطّل إحدى المرايا وجرّب حزمة بتوقيع غير صالح واقطع عملية تثبيت. تأكّد من أن التطبيق ما زال يبدأ التشغيل.

[مرجع المثال](/ar/libraries/ota/)

"983 53 نجوم "جيت هوب في 2026-12-04 [مصدر المؤشر](https://github.com/expo/expo)

## مقارنة مع FFCrate

### الدروب

#### `Expo`

ويقوم مستكشف روتر ببناء صفحات وملاحة من الملفات، ويدعم الروابط العميقة والطريق المشترك للمضيفين المتنقلين والشبكيين.

[توثيق المشروع](https://docs.expo.dev/router/introduction/)

#### FFCrate

ويربط مركز العمليات الميدانية في FFCrate طريق الملف بأنواع Rust ويخزن الدولة في حالة شاشة، ويمكن فتح طريق واحد في محطة Storybook لمضيفين مختلفين.

[توثيق FFCrate](/ar/libraries/routing/)

### تسليم الحاسوب المكتبي

#### `Expo`

ينشئ EAS Build الملفات التنفيذية. يوزّع EAS Update شيفرة JavaScript والموارد على بنى ذات إصدار تشغيل متوافق.

[توثيق المشروع](https://docs.expo.dev/eas-update/introduction/)

#### FFCrate

على macOS وWindows، ينزّل OTA في FFCrate الحزمة الموقّعة كاملة ويتحقّق منها. اختر حزمة محمولة أو مثبّتًا عبر الشبكة أو دون اتصال.

[توثيق FFCrate](/ar/libraries/ota/)

### وحدات البرمجيات المنسَّقة

#### `Expo`

وتوفر نماذج الاختبارات مؤشرات الأداء التطبيقية لأجهزة وقرارات ووسائط الإعلام.

[توثيق المشروع](https://docs.expo.dev/versions/latest/)

#### FFCrate

FFCrate توفير الخدمات Rust- الميثود والاستجابات المطبوعة للمضيفين الأصليين - تفحص شركات البناء القيود في البيانات، ويمكن أن يختار الهدف على الشبكة العالمية القدرات المتاحة على التعبئة.

[توثيق FFCrate](/ar/api/#ffcrate-build-properties)

## سجّل السلوك الأصلي

وضع قائمة بالنماذج المسدودة*، والتطبيق، والثقب، والمجالات المرتبطة به، والملامح الخاصة بمنظمة الدول الأمريكية، وكتابة ما يعمل حقاً في بناء التنمية.

## انقل الواجهة

حرّك مُخططاً وشاشة مُعرضة واحدة (لإرسال مسارات (نافيغيس ستاك) و (سين عندما يركضون بالقرب من هنا يجب أن يخدم المخطط القديم لفتح الرابط المضيف الحالي

## البيانات والمضيف

توزيع التصاريح وبناء المفاتيح في مشاريع البناء وبيانات المنصات، ماتش برو مودولز API إلى نوع من العقود واستضافة النظام.

## قارن النسختين

جمع القطع الأثرية للاختبار الموقع، التحقق من تحديث البيانات الموجودة، والصلة العميقة بعد البدء البارد، والسيناريو الرفض للإذن.

[توثيق المشروع](https://docs.expo.dev/versions/latest/)

## المكتبات والأدوات

- [React Native Reanimated](/ar/migrate/expo/reanimated/index.md)
- [FlashList](/ar/migrate/expo/flashlist/index.md)
- [React Native Gesture Handler](/ar/migrate/expo/gesture-handler/index.md)
- [Expo FileSystem](/ar/migrate/expo/expo-file-system/index.md)
- [Expo SecureStore](/ar/migrate/expo/expo-secure-store/index.md)
- [Expo Router](/ar/migrate/expo/expo-router/index.md)
- [الإشعارات التجريبية](/ar/migrate/expo/expo-notifications/index.md)
- [Expo Updates / EAS Update](/ar/migrate/expo/expo-updates/index.md)
- [Expo Image](/ar/migrate/expo/expo-image/index.md)
- [آلة تصوير تجريبية](/ar/migrate/expo/expo-camera/index.md)
- [الموقع](/ar/migrate/expo/expo-location/index.md)
- [Expo SQLite](/ar/migrate/expo/expo-sqlite/index.md)
- [Expo TaskManager / BackgroundTask](/ar/migrate/expo/expo-task-manager/index.md)
- [Expo AuthSession](/ar/migrate/expo/expo-auth-session/index.md)
- [Expo Print](/ar/migrate/expo/expo-print/index.md)
- [EAS Build / Submit / Workflows](/ar/migrate/expo/expo-build/index.md)
- [Expo Audio / Expo Video](/ar/migrate/expo/expo-av/index.md)
