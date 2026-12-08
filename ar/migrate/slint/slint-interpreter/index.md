# مترجم تحريري FFCrate

المكتبة: الحاجة إلى إضافة

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `ComponentCompiler, ComponentInstance` | مشهد، مشهد وتجميع الوقت |
| `Slint live preview, runtime source load` | `FFCrate preview, debug scene replacement` |

## انقل الوظيفة

(ب) القدرة على تحميل الملفات ذات الطابع العرفي - تركيب الوصلات البينية في Rust واستخدام استبدال مواقع Fast Refresh عند تطويرها، وفي سيناريوهات العمل، الحد من المدخلات إلى مادة الكيماويات.

### تحديد أماكن العمل والممتلكات الملزمة

التركيب الخلاصي، الملزمة والرد من الجهة المصممة إلى Rust- معدل الشاشات المحملة دينامياً منفصلاً بموجب العقد.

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

Compare the input property and the callback of the original scene.

### دورة العمل

نقل العرض المباشر لدورة التقديم على نفس التركيبات، واختيار نموذج بيانات مدعوم بدلا من النص البرنامجي، بالنسبة للتشكيلات الجارية.

`fast_refresh.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let revision = use_state(|| 1_u32);
    let draft = use_state(|| String::from("Project Atlas"));
    let replace = on_press(|e| {
        revision.update(e, |value| if *value == 1 { 2 } else { 1 })
    });
    let edit = on(ActionKind::Change, |e| {
        draft.set(e, e.action.value.clone())
    });
    let caption = if *revision.get() == 1 {
        "Comment · v1"
    } else {
        "Project note · v2"
    };

    view! {
        <Column gap={9.0}>
            <Field key={41} action={edit} label={caption} value={draft.get().as_str()}/>
            <Button key={replace} action={replace} label="Switch view version"/>
            <Text wrap={true} text="The draft keeps its state under key 41."/>
        </Column>
    }
}
```

**التحقّق من التغييرات**

غيّر التوقيع وتحقق إذا كانت الثروة لا تزال في موقع التزييف.

[مرجع المثال](/ar/libraries/fast-refresh/)

## تحقّق من النتيجة

التحقق من عدم وجود خيار غير معروف، وإنقاذ الدولة عند إعادة التأهيل، والسماح بأشكال البيانات الدينامية.

## ما يدعمه FFCrate

لا يحتوي FFCrate على مترجم شفوي توضيحي للملفات المستعملة.

[توثيق FFCrate](/ar/libraries/fast-refresh/) · [المصدر الرئيسي](https://docs.slint.dev/latest/docs/rust/slint_interpreter/)
