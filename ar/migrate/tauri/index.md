# Tauri ⁇ FFCrate

حدّد محتوى WebView الذي ستحتفظ به، واربط الأوامر التي تُرسل إلى مضيف Rust.

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `Tauri WebView, React/Vue frontend` | Scene and WindowSpec, ffcrate-webview |
| `invoke, #[tauri::command], managed State` | الإجراءات، الخدمات، الرسائل المصدق عليها |
| `Tauri plugin, permissions` | مجموعات النظام والطلب/الطلب |
| `Tauri Store, appDataDir` | (ستور) ffcrate-filesالواردات المستنسخة |
| `tauri build, updater, plugin store` | ffcrate-pack موقعة بمؤشر OTA |

## انقل الوظيفة

حرّكْ شاشةَ واحدة إلى نفس البياناتِ.

### WebView, Window and UI

اختيار النصوص التي يمكن التعبير عنها على أنها رموز مشتركة، وبالنسبة لأسطح HTML التي تحتوي على مصفوفين هامين، تختار موقع ويب فيو.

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

تحقق من النوافذ العادية، والتوافر، والصفحة المدمجة منفصلة.

[مرجع المثال](/ar/libraries/desktop/)

### الأفرقة والدولة والقدرات

Compare the Rust operation registered with the host. Both return an order label for a positive ID and an error for zero.

```rust
#[tauri::command]
fn open_order(id: u64) -> Result<String, String> {
    if id == 0 { return Err("Invalid order".into()); }
    Ok(format!("Order {id}"))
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

Supply 42 and 0 to both operations. Check the returned text and the validation error.

### Plugins and native queries

حدد العملية، ودعم المضيفين، والإذن المطلوب، واختيار محرر للنسخ، بما في ذلك إلغاء اللغات.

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

check for unavailable capacity and returns after system action.

### البيانات المتعلقة بالمخزونات والأماكن والمستعملين

إزالة تصدير المفاتيح، وترك القيم المرغوبة في التخزين القديم قبل التحقق من ذلك.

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

تحقق من النسخة المجهولة، وإعادة الاستيراد والقيمة مع Unicode.

### تجميع المعلومات المستكملة وتوقيعها

فصل هوية الطلب، ومفاتيح التوقيع، والإفراج المنتظم، وإنقاذ مسار استرداد منتظم للقطعة الأثرية المتضررة.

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

تحقق من مرأتين، توقيع غير صحيح وتراجع.

[مرجع المثال](/ar/libraries/ota/)

113,498 GitHub stars at 2026-12-04. [مصدر المؤشر](https://github.com/tauri-apps/tauri)

## مقارنة مع FFCrate

### Window and boundary UI

#### `Tauri`

تربط (توري) الوصلة البينية على شبكة ويب فيوي مع أوامر Rust

[توثيق المشروع](https://v2.tauri.app/concept/architecture/)

#### FFCrate

Describe the FFCrate interface and domain model with common Rust types for native Canvas. The built-in webView is available for isolated web screens.

[توثيق FFCrate](/ar/libraries/desktop/)

### تحديث المرفق

#### `Tauri`

(توري) يُحقق من توقيع القطعة الأثرية ويستخدم حزمة المنصات

[توثيق المشروع](https://v2.tauri.app/plugin/updater/)

#### FFCrate

FFCrate ويتحقق من الرقم القياسي والحزمة الموقعين، ويمكن أن يختار أحدث نسخة من عدة مرايا، وتصلح إصدارات أو صفحات جيت هوب لتوزيع الملفات.

[توثيق FFCrate](/ar/libraries/ota/)

## سجّل السلوك الأصلي

قائمة بالاحتجاج، والقدرات، والنوافذ، والقيادات البلوجينية، وبروتوكول الملفات، و IPC. Define what you need from Linux, officetop, and mobile host.

## انقل الواجهة

اختيار السكان الأصليين FFCrate نافذت أو على شبكة الإنترنت، أدمجت الجزء المعتمد على نظام HTML كشبكة ويب فيو مع نظام RPC الصريح، ونقل النوافذ المتبقية إلى التطبيق و WindowCommand.

## البيانات والمضيف

إعادة الاستخدام Rust القيادة من خلال الخدمات والحد من حافة الفيلق API المستوى، يُوفّر ملفات المستخدمين، أشكال وتوقيع الطرد.

## قارن النسختين

بالنسبة لكل نافذة، تحقق من الجر/الدروب، إغلاق، وصلات عميقة، صورة من طراز RPC، ونموذج الأمن على شبكة ويب فيو.

[توثيق المشروع](https://v2.tauri.app/concept/architecture/)

## المكتبات والأدوات

- [أوامر تاوري/ويفيو](/ar/migrate/tauri/tauri/index.md)
- [بلاي رايت](/ar/migrate/tauri/playwright/index.md)
- [Tauri Dialog](/ar/migrate/tauri/tauri-dialog/index.md)
- [Tauri Updater](/ar/migrate/tauri/tauri-updater/index.md)
- [Tauri Shell / sidecars](/ar/migrate/tauri/tauri-plugin-shell/index.md)
- [Tauri Store](/ar/migrate/tauri/tauri-store/index.md)
