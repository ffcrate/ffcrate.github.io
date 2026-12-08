# FFCrate

ניתן להעביר ספרייה

2,772 GitHub כוכבים ב 2026-12-04. [מקור אינדיקטור](https://github.com/AppAndFlow/react-native-safe-area-context)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `SafeAreaProvider, useSafeAreaInsets` | `Scope::use_safe_area, SafeArea` |
| `initialWindowMetrics, metrics update` | `use_viewport, ViewportSnapshot` |

## הסבת התכונה

לתרגם את הספק ועמודים לדימוי FFCrate בטוח.עבור את הקצוות שכבר שימשו לעצים הנקנים ולהוסיף את ההזדהות פעם.

### הגבול של האזור הבטוח

בדוק היכן מערכת ההפעלה או ההורה כבר אכלה את הקצה, הוסף רק את היסודות הנותרים ואת ה ⁇ שלך.

`use_safe_area.rs`

```rust
#[cfg(feature = "safe-area")]
fn inset_panel(cx: &mut ffcrate::hooks::Scope<'_>) -> ffcrate::Node {
    let insets = cx
        .use_safe_area()
        .unwrap_or(ffcrate::SafeArea::ZERO)
        .insets();
    let padding = ffcrate::Edges {
        top: insets.top() + 12.0,
        bottom: insets.bottom() + 12.0,
        left: insets.left() + 12.0,
        right: insets.right() + 12.0,
    };
    ffcrate::view! {
        <View class="bg-canvas" padding_edges={padding}>
            <Heading level={1} text="Orders" />
        </View>
    }
}
```

**בדיקת השינויים**

לבדוק את האזור העליון עם הקיצוץ ולא הפחתה כפולה.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

### המסגרת הראשונה והפך

לפני המדידה הראשונה, השתמש בנפילה שנבחרה לאחר התפנית, לצלם תמונה עקבית אם ההחלטה תלויה בגודל ובנטייה.

`use_viewport.rs`

```rust
#[cfg(all(feature = "dimensions", feature = "orientation"))]
fn geometry_status(cx: &mut ffcrate::hooks::Scope<'_>) -> ffcrate::Node {
    let status = match cx.use_viewport() {
        Some(snapshot) => format!(
            "{} px · {:?} · revision {}",
            snapshot.dimensions.content().width(),
            snapshot.orientation.screen,
            snapshot.revision
        ),
        None => "Waiting for window measurement".to_owned(),
    };
    ffcrate::view! { <Text text={status} /> }
}
```

**בדיקת השינויים**

השווה כניסה קרה, סיבוב ושינויים בגודל המערכת של טקסט.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

## בדקו את התוצאה

בדוק את המסגרת הראשונה, הפוך, חיתוך מסך ומקלדת. בנפרד להשוות תמונה למארח.

## במה FFCrate תומך

הפצת התרעות בין מערכת לפאנלים משלה נקבעת על ידי היישום.

[תיעוד FFCrate](/he/api/#ffcrate-safe-area) · [מקור ראשוני](https://appandflow.github.io/react-native-safe-area-context/)
