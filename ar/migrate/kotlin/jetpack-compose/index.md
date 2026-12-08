# مركبة جيب FFCrate

UI-tulkit · Partial coating

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `@Composable, Modifier, LazyColumn` | Node, View and Content Features |
| `remember, LaunchedEffect, DisposableEffect` | `Scope, use_state, use_effect` |

## انقل الوظيفة

تحويلات مركبه، مخططات متحركة/سيارات متطورة، وتذكّر (سافيت) إلى (نود) و(غيست ديتورت) و(الخنازير) و(الطلقات الصاروخية)

### أماكن مركبـة ومفتوحة

تحويل المدخلات إلى قيم Rust، وتلقي الطفل في المكوّن الزمني؛ وإنقاذ القائمة من النموذج.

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

Compare the substitution of two different lines.

### التذكير والآثار

فالأقسام هي أسماء الخطافات، والآثار هي العمل الخارجي للالتزام، والمعالين مطلوبة لإعادة التسجيل.

`use_effect.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn editor(cx: &mut Scope<'_>) -> Node {
    let field = use_element_ref();
    use_effect((), move |commands| {
        field.focus(commands);
        None
    });
    view! { <Input reference={field} placeholder="Draft" /> }
}
```

**التحقّق من التغييرات**

تحقق من إعادة الإنشاء بمفتاح جديد و دورة حياة الأثر

[مرجع المثال](/ar/libraries/hooks/#api)

## تحقّق من النتيجة

تفقّد (كومباك) و(آرتي إل) و(آرتي) Android الشحنة الخلفية بعد إعادة الشحن والتحول.

## ما يدعمه FFCrate

(أندروك فيو) والأسطح المبنيّة في حاجة إلى مكيّف أصليّ، لا يُمكن تشغيل الركض.

[توثيق FFCrate](/ar/libraries/layout/) · [المصدر الرئيسي](https://developer.android.com/compose)
