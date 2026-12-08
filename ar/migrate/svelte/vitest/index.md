# Vitest ⁇ FFCrate

Tool · Need an adapter

17,633 نجوم جيت هوب في 2026-12-04. [مصدر المؤشر](https://github.com/vitest-dev/vitest)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `test, expect, vi.mock` | اختبارات الشحن وخصائصه واختباره |
| `jsdom, fake timers, render` | FFCrate Testkit and Scene Time |

## انقل الوظيفة

إجراء اختبارات السلوك لنقلها إلى اختبارات وحدة Rust واختبارات المشاهد مع ffcrate-testkit

### الاختبارات النظيفة والمعالين

إعادة كتابة اختبارات قواعد العمل في Rust- جعل المصدر الخارجي للمواصفات الواضحة، ووفر المدخلات والأجوبة الأصلية.

`services.rs`

```rust
use ffcrate::{Node, hooks::Scope, view};
use std::rc::Rc;

struct WorkspaceName(&'static str);

fn workspace(cx: &mut Scope<'_>) -> Node {
    let label = cx
        .use_service::<WorkspaceName>()
        .map_or("Personal", |name| name.0);
    view! { <Text text={label} /> }
}

fn project(cx: &mut Scope<'_>) -> Node {
    cx.provide_services(
        |services| services.insert(Rc::new(WorkspaceName("Design"))),
        |cx| cx.child("workspace", workspace),
    )
}
```

**التحقّق من التغييرات**

وينبغي أن تسفر نفس التركيبات عن نفس النتائج والأخطاء.

[مرجع المثال](/ar/libraries/hooks/#api)

### DOM, timers and UI effects

وبالنسبة للموقع غير الرسمي، فإن المشاهد منفصلة عن الشبكة، ولا تزال أجزاء الحشد تحقق من E2E، ومشهد Rust يدار مع الوقت الخاضع للمراقبة.

`reducer.rs`

```rust
use ffcrate::{Action, ActionKind, Model, Node, Scene, View, WindowCommand, view};

const ADD: u64 = 10;
const RESET: u64 = 11;
struct Counter;

impl Scene for Counter {
    fn view(&self, model: &Model, _: &View) -> Node {
        let count = model.get("count").parse::<u32>().unwrap_or_default();
        view! {
            <View class="p-6 gap-4 bg-canvas">
                <Text class="text-2xl text-primary" text={format!("Count {count}")} />
                <Button action={ADD} label="Add" />
                <Button action={RESET} label="Reset" />
            </View>
        }
    }

    fn update(&self, model: &mut Model, action: &Action, _: &mut Vec<WindowCommand>) {
        let current = model.get("count").parse::<u32>().unwrap_or_default();
        let next = match (action.kind, action.id) {
            (ActionKind::Press, ADD) => current.saturating_add(1),
            (ActionKind::Press, RESET) => 0,
            _ => return,
        };
        model.set("count", next.to_string());
    }
}
```

**التحقّق من التغييرات**

Compare tapping, transitioning and waiting without manual delays.

## تحقّق من النتيجة

مقارنة نتائج الاختبار في كلتا النسختين وتحقق من الصورة على نفس الحجم والضباب.

## ما يدعمه FFCrate

ويجري الاستعاضة عن أجهزة توقيت مزيفة وأجهزة معلومات إضافية من طراز Fake Timers وGBIs بخدمات مزورة من طراز Rust، ويجري حالياً إزالة البروسر E2E بصورة منفصلة.

[توثيق FFCrate](/ar/api/#ffcrate-testkit) · [المصدر الرئيسي](https://vitest.dev/guide/)
