# FFCrate

المكتبة: تحتاج إلى مكيّف

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `run_native, NativeOptions, eframe::App` | حاسوب مكتبي: الطلب وويندو سبيك |
| `Storage, App::save` | صورة ومخزن مصورة |

## انقل الوظيفة

خذ الإطار الإلكتروني: App::update in Scene and the domain structure, CreationContext to the host assembly point.

### حلقة إطلاق ونوافذ ومناسبات

(أ) نقل ملكية المنبر وممتلكات النافذة إلى مضيف نظام التشغيل الآلي، وتُنقل المهام التي قام بها الحاسوب الإلكتروني في المستجدات إلى موقع سيني.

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

فتح واستعادة النافذة بعد الرياح.

[مرجع المثال](/ar/libraries/desktop/)

### الحفاظ على ولاية الحاسوب الإلكتروني

جمع فقط أماكن العاده، إعداد نسخة التصدير، إعادة موارد السكان الأصليين عندما تفتح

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

افتحي النسخة القديمة و أعيدي التصميم

## تحقّق من النتيجة

تحقق من إعادة سحب على الطلب، الأحذية في البداية، إنقاذ الدولة، وبعض النوافذ.

## ما يدعمه FFCrate

ولا تتواصل أساليب الحاسوب المتدفقة والضعيفة كبديل من طراز FFCrate.

[توثيق FFCrate](/ar/libraries/desktop/) · [المصدر الرئيسي](https://docs.rs/eframe/latest/eframe/)
