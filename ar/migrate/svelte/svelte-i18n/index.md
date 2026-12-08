# Svelte-i18n ⁇ FFCrate

المكتبة؛ التغطية الجزئية

378 1 نجوم جيت هوب في 2026-12-04. [مصدر المؤشر](https://github.com/kaisermann/svelte-i18n)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `init, addMessages, $format` | Locale, Catalog and Locale Fallback |
| `locale.set, waitLocale, dictionary` | تحميل السياقات والصور |

## انقل الوظيفة

نقل القاموس الخاص برسالتك، متجر محلي، وتراجع إلى FFCrate Guidey, and define the swap format, currency, dates, and language of the first SSR frame.

### التسجيل الاستبدادي والشكل

احفظ مفاتيح الإسم و التراجع تحقق من الأشكال المختلفة للرقم باستخدام التركيبات القديمة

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

فتح الصفحة بلغتين وتحقق من الأرقام.

### تغيير الرسائل المحلية والرسائل المتعلقة بالإسينك

تحديث المنطقة عندما يكون القاموس جاهزاً، بالنسبة لـ (SSR)، يمرّ أول موقع محلي مع البيانات لتجنب تغيير التوقيع عند التهوية.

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

فتح أول نظام HTML باللغة المنشودة وتغيير الموقع من الشكل.

[مرجع المثال](/ar/libraries/hooks/#api)

## تحقّق من النتيجة

التحقق من اللغة عند الدخول مباشرة إلى الجبهة الثورية المتحدة الثورية، وبعد تحميلها Wasmأضف اختبار RTL، ومفتاح تعددي وغير معروف.

## ما يدعمه FFCrate

بالنسبة للرسائل المعقدة، تطابق أولاً مع النسيج الأصلي لوحدة العناية المركزة مع نماذج الدليل المحلي.

[توثيق FFCrate](/ar/api/#ffcrate-i18n) · [المصدر الرئيسي](https://github.com/kaisermann/svelte-i18n)
