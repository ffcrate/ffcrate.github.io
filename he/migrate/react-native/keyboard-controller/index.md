# FFCrate

ניתן להעביר ספרייה

3,769 כוכבי GitHub ב-2026-12-04. [מקור אינדיקטור](https://github.com/kirillzyusko/react-native-keyboard-controller)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `KeyboardStickyView, KeyboardChatScrollView` | `KeyboardStickyView, KeyboardChatScrollView` |
| `KeyboardAwareScrollView, useKeyboardHandler` | `ScrollView, KeyboardStickyView, viewport` |

## הסבת התכונה

לאסוף את הטופס על KeyboardStickyView, השתמש במקלדתChatScrollView עבור צ'אט.חסוך את העוגן רשימה בעת הוספת הודעות להגביל את צמיחת השדה.

### מלחין וצ'אט

לזהות את הבעלים הבלעדי של פיצוי המקלדת, לשלוח הודעות ו טיוטות מפתחות יציבים.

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

פוקוס למטה, מסתור אינטראקטיבי ו doscroll לבדוק iOS ו Android.

### צורה ושדות מורכבים

עבור אירועים מקלדת, השתמש במדידות מארחות, להגביל את הגידול שדה לגובה, לבדוק בנפרד את הגלול הקן של שדה הטקסט.

`text_area.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn text_area(cx: &mut Scope<'_>) -> Node {
    let note = use_state(|| String::from("Review the layout\nCheck the item count"));
    let edit = on(ActionKind::Change, |e| {
        note.set(e, e.action.value.clone())
    });
    view! {
        <Column gap={8.0}>
            <Field key={edit} action={edit} label="Note of" multiline value={note.get().as_str()}/>
            <Text text={format!("Lines: {}", note.get().lines().count())}/>
        </Column>
    }
}
```

**בדיקת השינויים**

הזן קווים רבים בתחתית הצורה והגללה בתוך השדה.

[תיעוד הדוגמה](/he/components/text-area/)

## בדקו את התוצאה

בדוק את המעלית חלקה על שני המארחים הניידים, שינוי IME, הסתה אינטראקטיבית וסיבוב המכשיר.

## במה FFCrate תומך

שקול את ההתנהגות של המקלדת של מערכת ההפעלה מסוימת ואת גרסת API המארחת.

[תיעוד FFCrate](/he/libraries/controls/) · [מקור ראשוני](https://kirillzyusko.github.io/react-native-keyboard-controller/)
