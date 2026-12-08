# ngx-translate ⁇ FFCrate

المكتبة؛ التغطية الجزئية

4.660 نجوم جيت هوب في 2026-12-04. [مصدر المؤشر](https://github.com/ngx-translate/core)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `TranslateService, TranslateLoader` | المحليون والكتالوج |
| `translate pipe, onLangChange, instant` | Context image Locale ⁇ and the observed image |

## انقل الوظيفة

نقل المفاتيح، والتراجع اللغوي، والاستعاضة عن دليل FFCrate، وتحويل الموقع إلى حالة الطلب.

### دليل المشتركون والخريف

ضعي المفاتيح في الفهرس الذي تقومين بفحصه وإنقاذ قاعدة التداعيات من أجل اللغات القابلة للتحميل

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

تحقق من المفتاح المفقود و بطاقة غير مدعومة

### القراصنة وتغيير اللغة

يستعاض عن الأنبوب بوظيفة الشكل خارج السياق، ويستكمل تغيير اللغة ما يرتبط بها من طلقات وتوقيعات ميدانية.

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

Switch the language with the active form and check draft.

[مرجع المثال](/ar/libraries/hooks/#api)

## تحقّق من النتيجة

تحقق من تغيير اللغة أثناء الحوار المفتوح، والمفتاح المفقود، وتوجهات RTL.

## ما يدعمه FFCrate

تحميل ومسؤولي الترجمة المفقودة كعقد مكيف.

[توثيق FFCrate](/ar/api/#ffcrate-i18n) · [المصدر الرئيسي](https://ngx-translate.org/)
