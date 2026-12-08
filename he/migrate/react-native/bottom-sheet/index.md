# גורום מתחת לשיטה FFCrate

ארכיון תגיות: Partial Cover

9,113 GitHub כוכבים ב 2026-12-04. [מקור אינדיקטור](https://github.com/gorhom/react-native-bottom-sheet)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `BottomSheet, snapPoints, enableDynamicSizing` | שם הסרטון: Sheet, Layer, Content Measurement |
| `BottomSheetTextInput, BottomSheetScrollView` | `KeyboardStickyView, GestureDetector` |

## הסבת התכונה

העברת נקודות, רקע מודולי ומכלול ל- ffcrate-bottom-sheet או דילוג לתסריט פשוט.הגדיר במפורש את התנהגות הבעלות והמקלדת.

### בנוי-in Layer ו-Sp נקודות

תאר את המיקומים המותרים, גודל מקסימלי ומיקום עבור האזור הבטוח.אחסן את הפתיחה במודל המסך הביתי.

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

**בדיקת השינויים**

לבדוק תוכן קצר וארוך בשני הכיוונים.

[תיעוד הדוגמה](/he/components/bottom-sheet/)

### Keyboard ו-Kned Scrolling

לקבוע את העדיפות של גלילה אנכית וגרור גיליון ובעל אחד של מעלית המקלדת.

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

**בדיקת השינויים**

לאט לאט למשוך את הרשימה ולאחר מכן להעביר את הפאנל עם המקלדת פתוח.

## בדקו את התוצאה

בדוק את ה- iOS ו- Android.

## במה FFCrate תומך

אינטראקציות מורכבות עם מחוות קינן נקודות תמונה לא סטנדרטיות לבדוק בנפרד.

[תיעוד FFCrate](/he/api/#ffcrate-bottom-sheet) · [מקור ראשוני](https://gorhom.dev/react-native-bottom-sheet/)
