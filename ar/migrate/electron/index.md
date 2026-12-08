# Electron ⁇ FFCrate

تتبّع طلبات عملية الرسم عبر preload وIPC قبل نقل النافذة الأولى.

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `BrowserWindow, nativeTheme, BrowserView` | WindowSpec, Stage and WebView |
| `main, renderer, preload, ipcMain.handle` | الإجراءات المطبعة وعبر الحدود |
| رد الفعل، أو Vue أو DOM في صانع | `view!, Node, Scope` |
| `app.getPath, electron-store` | ffcrate-files, Store, schema check |
| `electron-builder, autoUpdater` | `ffcrate-pack, ffcrate-ota` |

## انقل الوظيفة

حرّكْ شاشةَ واحدة إلى نفس البياناتِ.

### نافذة الصدر والتطبيق

التركيز على النوافذ والوضع وقائمة طعامك المحتوى الذي يعتمد على كروميوم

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

افتح النافذة الثانية وتحقق من الموضوع والأحجام ومجالات التركيز.

[مرجع المثال](/ar/libraries/desktop/)

### IPC, preload and commands

Compare the operation after the host has verified the sender and decoded the payload. Pass a nonnegative integer to each implementation.

```javascript
function openOrder(id) {
  if (id === 0) throw new Error("Invalid order");
  return `Order ${id}`;
}
```

`validated_order.rs`

```rust
fn open_order(id: u64) -> Result<String, &'static str> {
    (id > 0)
        .then(|| format!("Order {id}"))
        .ok_or("Invalid order")
}
```

**التحقّق من التغييرات**

Invoke the operation with 42 and 0. Check the resulting label and the error.

### نقل مكونات الصانع

اختر دليلاً للمبادرة الموحدة الأصلية، وتحرك طريقاً واحداً، ووفر التصاريح ومعالجي العمليات الرئيسيين العاملين إلى أن يتم استبدال الحدود المناسبة.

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

تفقد نفس الشاشة على macOS / Windows مع لوحة مفاتيح وموضوع.

### الملفات وتقسيم الحقوق والسياقات

نسخ البيانات التطبيقية من خلال نسخة نسخة، نقل أسرار المستخدم والإطارات مع مختلف المكيفين.

`versioned_import.rs`

```rust
use std::collections::BTreeMap;

#[derive(Default, Debug, PartialEq, Eq)]
struct Preferences {
    compact: bool,
    limit: u32,
}

fn read_export(fields: &BTreeMap<String, String>) -> Result<Preferences, &'static str> {
    if fields.get("version").map(String::as_str) != Some("1") {
        return Err("unsupported export version");
    }
    Ok(Preferences {
        compact: fields
            .get("compact")
            .ok_or("missing compact")?
            .parse()
            .map_err(|_| "invalid compact flag")?,
        limit: fields
            .get("limit")
            .ok_or("missing limit")?
            .parse()
            .map_err(|_| "invalid page limit")?,
    })
}
```

**التحقّق من التغييرات**

تحقق من الإطلاق بدون ملفات، ونسخة غير متوافقة، وهجرة المستخدمين.

### الطرود، المصل، آلة التألق

(ب) جمع الناقل المحمول والغير، والتحقق من توقيع النظام وطريق بيانات المستخدمين، التأهل الآلي بعد اختبارات التركيب.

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

قم بتجهيز نظيف ثم رفع مستوى من الإطلاق القديم

[مرجع المثال](/ar/libraries/pack/)

[مصدر المؤشر](https://github.com/electron/electron)

## مقارنة مع FFCrate

### مضيف الطلب

#### `Electron`

Electron separates main, preload and renderer and supplies the Chromium environment.

[توثيق المشروع](https://www.electronjs.org/docs/latest/tutorial/process-model)

#### FFCrate

وتسحب نافذة FFCrate الأصلية شجرة Rust عن طريق الجهة المضيفة، ويمكن ربط منطق المشهد وقيادات المنصات بصورة مباشرة أو عن طريق واجهة من نوعها.

[توثيق FFCrate](/ar/libraries/desktop/)

### تسليم النسخ المكتبية

#### `Electron`

إلكترون يستخدم مجموعة أدوات التغليف الخاصة به من أجل القطع الأثرية والتركيبات.

[توثيق المشروع](https://www.electron.build/)

#### FFCrate

ويجمع FFCrate متغيرات محمولة ومتنقلة على شبكة الإنترنت وخارجية من مشروع واحد: يتم بناء شاشات التعبئة والتركيب على SDK الخاصة به.

[توثيق FFCrate](/ar/libraries/pack/)

## سجّل السلوك الأصلي

Inventory main/preload/renderer, BrowserWindow, IPC, menu, push, and file rights. Secure the storage and existing update channel.

## انقل الواجهة

يستعاض عن بروزر ويندو بالأصل القومي FFCrate النوافذ، وفروا إختيار الملفات/أحداث النظام من الخارج، حرّكوا طريقاً واحداً، اتركوا محتوياتها مع إدارة الشؤون الداخلية API في موقع "ويبو" معزول

## البيانات والمضيف

اختيار حدود قيادة مصممة بدقة، تحويل تخزين المستخدمين تحت نسخة من ملفك، التوقيع والمستجدات الآلية يهاجران في إطلاق منفصل مع عودة.

## قارن النسختين

تحققي من الحالة الثانية، "إس إس" مفتوح، وصلات، وإستئناف، وتركيب، وإنقاذ ملامح مستخدميك.

[توثيق المشروع](https://www.electronjs.org/docs/latest/tutorial/process-model)

## المكتبات والأدوات

- [بلاي رايت](/ar/migrate/electron/playwright/index.md)
- [electron-builder](/ar/migrate/electron/electron-builder/index.md)
- [electron-store](/ar/migrate/electron/electron-store/index.md)
- [electron-log](/ar/migrate/electron/electron-log/index.md)
- [Tauri Updater](/ar/migrate/electron/tauri-updater/index.md)
