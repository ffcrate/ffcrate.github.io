# UIKit FFCrate

SDK ; Needs an adapter

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `UIViewController, UITableView, UIStackView` | `Scene, View, FlashList` |
| `addChild, delegate, safeAreaInsets` | رسائل مدمجة، مرئية |

## انقل الوظيفة

اختاري شاشة تحت مشرف واحد، ووفري الملاحة الوالدية، ومدير لوحة المفاتيح، والحقوق. FFCrate ويربط المندوبون الأحداث عن طريق التنفيذ العابد والكانفاسي.

### المراقب المالي والقائمة

نقل مسؤولية المتحكم عن البيانات والمدخلات حرك الطاولة بقطع مستقرة وطول الصف

`flash_list.rs`

```rust
use ffcrate::{FlashItem, Node, hooks::Scope, view};

fn flash_list(_cx: &mut Scope<'_>) -> Node {
    let items = (1..=50).map(|i| FlashItem::new(i, format!("Project {i:02}"), "Design"));
    view! { <FlashList key={13} height={160.0} row_height={38.0} overscan={2} items={items}/> }
}
```

**التحقّق من التغييرات**

Open the list with mixed altitudes, change the Dynamic Type.

[مرجع المثال](/ar/components/flash-list/)

### المندوبون والمندوبون والمنطقة الآمنة

أنقذوا (يوكيت) كوالد للمشهد مرّوا المنطقة الآمنة والأبعاد ذات مرة، والمساندة من خلال بروتوكول معروف

`host_command.rs`

```rust
enum Command {
    OpenOrder(u64),
    Cancel,
}

fn decode(name: &str, payload: &str) -> Option<Command> {
    match name {
        "open-order" => Some(Command::OpenOrder(payload.parse().ok()?)),
        "cancel" if payload.is_empty() => Some(Command::Cancel),
        _ => None,
    }
}
```

**التحقّق من التغييرات**

تحقق من الدور، لوحة المفاتيح وإغلاق الحاوية.

## تحقّق من النتيجة

Compare life cycle with dismiss, sheet, rotation and task shift, VoiceOver and native gestures.

## ما يدعمه FFCrate

ليس هناك ملفوف آلي مجهز من طراز UIViewController لأي مشروع. API ويحفظ مكيف التطبيقات التكامل.

[توثيق FFCrate](/ar/api/#ffcrate-brownfield) · [المصدر الرئيسي](https://developer.apple.com/documentation/uikit)
