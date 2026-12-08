# Gorhom Bottom Sheet ⁇ FFCrate

المكتبة؛ التغطية الجزئية

9113 نجوم جيت هوب في 2026-12-04. [مصدر المؤشر](https://github.com/gorhom/react-native-bottom-sheet)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `BottomSheet, snapPoints, enableDynamicSizing` | قذيفة القذارة، لاير، قياس المحتوى |
| `BottomSheetTextInput, BottomSheetScrollView` | `KeyboardStickyView, GestureDetector` |

## انقل الوظيفة

حركوا نقاط التصوير وخلفية الموديل و حاوية التنظيف إلى ffcrate-bottom-sheet أو ديالوك للنص البسيط

### بناء طبقة ونقاط سريعة

يرجى وصف المواقع المسموح بها، والحد الأقصى للحجم والتنسيب في المنطقة الآمنة، وتخزين الافتتاح في نموذج الشاشة المنزلية.

`bottom_sheet.rs`

```rust
use ffcrate::{GlobalId, Node, hooks::Scope, view};

fn bottom_sheet(cx: &mut Scope<'_>) -> Node {
    use ffcrate_bottom_sheet::{BottomSheet, Detent, State};
    let id = GlobalId::new(214_510);
    let sheet = BottomSheet::new(
        id,
        214_511,
        "Project filters",
        &[
            Detent::Points(175.0),
            Detent::Fraction(0.58),
            Detent::Fraction(0.94),
        ],
    );
    let state = State::load(cx.model(), cx.window(), id);
    let (size, insets) = super::geometry(cx.model(), cx.window());
    let panel = sheet.render(
        state,
        size,
        insets,
        Some(sheet.close_button("Close")),
        [view! { <Text text="Filter projects" /> }],
        None,
    );
    view! {
        <View gap={10.0}>
            <Button key={214_521} action={sheet.open_action()} label="Open sheet" />
            {panel}
        </View>
    }
}
```

**التحقّق من التغييرات**

تحقق من المحتوى القصير والطويل في كلا الاتجاهين.

[مرجع المثال](/ar/components/bottom-sheet/)

### لوحة مفاتيح وملفات محشوة

تحديد أولوية التنظيف الرأسي وبطاقة الجر ومالك واحد من مصعد لوحة المفاتيح

`keyboard.rs`

```rust
use ffcrate::{KeyboardChatScrollView, KeyboardStickyView, Node, view};

fn conversation(messages: impl IntoIterator<Item = Node>, draft: &str) -> Node {
    KeyboardChatScrollView::new(701, messages)
        .gap(6.0)
        .with_composer(KeyboardStickyView::new(
            view! { <Field key={702} action={703} label="Message" value={draft} /> },
        ))
        .into()
}
```

**التحقّق من التغييرات**

ببطء سحب القائمة ثم نقل اللوحة مع لوحة المفاتيح مفتوحة.

## تحقّق من النتيجة

تفقد (سويب) ، تفرقع بعد التحرك السريع ، تُعيد لوحة المفاتيح و تُقلع وتعود iOS و Android.

## ما يدعمه FFCrate

وتتحقق التفاعلات المعقدة مع لفتات مضللة ونقاط سريعة غير عادية بصورة منفصلة.

[توثيق FFCrate](/ar/api/#ffcrate-bottom-sheet) · [المصدر الرئيسي](https://gorhom.dev/react-native-bottom-sheet/)
