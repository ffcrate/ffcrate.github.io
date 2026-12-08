# FlashList

ارسم الجزء الظاهر من قائمة طويلة باستخدام قيم FlashItem ذات مفاتيح.

منابر - macOS, Windows and the web.

[Storybook Controls](/playground/components/flash-list/) · [مثال على البناء](/playground/embed/components/flash-list/)

## JSX

```rust
use ffcrate::{FlashItem, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, records: Vec<FlashItem>) -> Node {
    let key = cx.action("lines");
    view! { <FlashList key={key} height={210.0} row_height={38.0} items={records}/> }
}
```

## مثال

```rust
use ffcrate::{FlashItem, Node, hooks::Scope, view};

fn flash_list(_cx: &mut Scope<'_>) -> Node {
    let items = (1..=50).map(|i| FlashItem::new(i, format!("Project {i:02}"), "Design"));
    view! { <FlashList key={13} height={160.0} row_height={38.0} overscan={2} items={items}/> }
}
```

## الطرائق

- `items` (`Iterable<FlashItem>`) - السجلات حسب ترتيب العرض.
- `row_height / overscan` (`f32 / usize`) - بنفس الدرجة ارتفاع وعدد خطوط الغيار.
- `action` (`u64`) - البند Press action for pressed entry.

### بيانات بدلاً من شجرة

نقل كل سجل `FlashItem` مع معرف دائم، الاسم والخط الثاني.للاختبار الأداء يمكنك إنشاء مصدر رقمية عبر `numbered`.

### الأنشطة والإنتاجية

يذوب Renderer النافذة المرئية والعديد من الخطوط الخلفية.عند النقر، اقرأ `Action::item` لتحديد السجل بعد تصنيف أو تصفية.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.flash_list)
