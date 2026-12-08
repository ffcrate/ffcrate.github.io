# الهيكل المركب FFCrate

المكتبة؛ التغطية الجزئية

15,047 GitHub stars at 2026-12-04. [مصدر المؤشر](https://github.com/pointfreeco/swift-composable-architecture)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `Reducer, StoreOf, Action` | النموذج النوعي والتقليل النقي |
| `@Dependency, TestStore, Effect.cancel` | الخدمات والأفرقة الخاضعة للمراقبة |

## انقل الوظيفة

(ب) مقياس الحركة والعمل والدولة التي لديها تحديثات من نوعها - فيما يتعلق بالمخازن الواسعة النطاق، تحدد إحالة الأحداث من موقع الطفل، وتوضح الآثار بوضوح لإلغائها بواسطة الهوية.

### الدولة والعمل والحد

توفير مجموعة من الإجراءات وإلغاء مناطق الدولة، والآثار المترتبة على ذلك في أوامر التطبيق.

`typed_state.rs`

```rust
#[derive(Clone, Debug, Default, PartialEq, Eq)]
struct Orders {
    selected: Option<u64>,
}

enum Message {
    Select(u64),
    Leave,
}

fn reduce(state: &mut Orders, message: Message) {
    state.selected = match message {
        Message::Select(id) => Some(id),
        Message::Leave => None,
    };
}
```

**التحقّق من التغييرات**

تنفيذ سلسلة واحدة من الإجراءات في تنفيذين.

### الإعالة، وخزن الاختبارات، وإلغاء

يستعاض عن المصدر الخارجي بتنفيذ اختباري، لتحديد الهوية والقاعدة عند إزالة منطقة البنت، وذلك من أجل الآثار العكسية.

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

تحقق من الحالة بعد الإلغاء وإعادة البدء

[مرجع المثال](/ar/libraries/hooks/#api)

## تحقّق من النتيجة

Replay the original TestStore trace, abolish by ID and conflict of two answers.

## ما يدعمه FFCrate

ويجب مضاهاة تجاوزات التبعية في إطار التقييم القطري المشترك والمراقبة الكلية مع الخدمات والصور.

[توثيق FFCrate](/ar/libraries/core/) · [المصدر الرئيسي](https://github.com/pointfreeco/swift-composable-architecture)
