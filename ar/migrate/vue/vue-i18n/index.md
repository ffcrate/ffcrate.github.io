# Vue I18n ⁇ FFCrate

المكتبة؛ التغطية الجزئية

2،723 نجوم جيت هوب في 2026-12-04. [مصدر المؤشر](https://github.com/intlify/vue-i18n)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `createI18n, t, plural, fallbackLocale` | المحلية، والكتالوج، والبلورال |
| `d(), n(), locale.value, lazy messages` | محلي وقطعة من البيئات |

## انقل الوظيفة

:: مفاتيح رسائل التصدير، والقيم المفهومة، والقواعد التعددية/الاختيارية - مواءمة الشكل مع دليل ffcrate-i18n، وإنقاذ الانقطاعات اللغوية، وتأليف التاريخ.

### كتالوجات، سقوط وتكاثر

ضع المفاتيح في دليل قابل للتحقق مقارنةً بالأشكال التعددية والتراجع عن الترجمات المفقودة

`locale.rs`

```rust
#[cfg(feature = "i18n")]
use ffcrate::i18n::Locale;

#[cfg(feature = "i18n")]
fn format_count(preferred: &[&str], fallback: Locale, total: i64) -> String {
    let locale = Locale::choose(preferred.iter().copied(), fallback);
    locale.integer(total)
}
```

**التحقّق من التغييرات**

check 0, 1, 2 and 5 and the unfamiliar locale tag.

### الشكليات والديناميات المحلية

ويُشكل التاريخ والرقم حسب الموقع المحلي الحالي، ولتغيير اللغة، تبديل المُقدِّم والنسخة الدليلية بعد التنزيل.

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

Change the locale with the open editable field and check the input.

[مرجع المثال](/ar/libraries/hooks/#api)

## تحقّق من النتيجة

تحقق من المزايدة، التعددية باللغة العربية، عدم وجود شكل رئيسي ومتغير في كل موقع محلي.

## ما يدعمه FFCrate

وينبغي مواءمة شكل الرسائل والربط اللغوي الكسول.

[توثيق FFCrate](/ar/api/#ffcrate-i18n) · [المصدر الرئيسي](https://vue-i18n.intlify.dev/guide/)
