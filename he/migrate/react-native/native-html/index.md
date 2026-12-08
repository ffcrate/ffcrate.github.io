# תגובה Native Render HTML FFCrate

ארכיון תגיות: Partial Cover

3,653 כוכבי GitHub ב 2026-12-04. [מקור אינדיקטור](https://github.com/meliorence/react-native-render-html)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `RenderHTML, source, tagsStyles` | ffcrate-html וקישור מדיניות |
| `custom HTMLElementModel, renderers, images` | RichDocument, Image and Fiter nodes |

## הסבת התכונה

מקורות HTML נפרדים, שמותר לתכונות, קישורים, ומדריכים מותאמים אישית, נעו ב-HTML באמצעות ffcrate-html . עבור דף מורכב, השתמש ב- WebView או Node מפורש.

### HTML וקישורים מאובטחים

הגדר בצד תת-קבוצה של סימון ומתאים לקישורים חיצוניים. סגנונות HTML תוצאה של מבט נתמך עם המארח בראש.

`rich_editor.rs`

```rust
use ffcrate::{Node, RichDocument, TextStyle, hooks::Scope, view};

fn rich_editor(_cx: &mut Scope<'_>) -> Node {
    let document = RichDocument::new()
        .span(
            "Project Atlas",
            TextStyle {
                bold: Some(true),
                size: Some(17.0),
                ..TextStyle::default()
            },
        )
        .text("\nAdd a note to the draft.");
    view! {
        <TextArea key={25} height={110.0} document={document}
                  accessible_name="Formated note"/>
    }
}
```

**בדיקת השינויים**

בדוק את הכותרת, הרשימה והטיפול של פריט לא ידוע.

[תיעוד הדוגמה](/he/components/rich-editor/)

### תמונות בנויות ומדריכים מותאמים אישית

בחר את משאב התמונה מן הסימון ולהתאים את הגודל והתאים. עבור מתרגם מותאם אישית, לתאר את הסימנטיקה ואת הנפילה.

`image.rs`

```rust
use ffcrate::{ImageFit, Node, component, hooks::Scope, view};

#[component]
fn image(cx: &mut Scope<'_>) -> Node {
    let cover = use_state(|| false);
    let fit = on_press(|e| cover.update(e, |value| !value));
    let (mode, label) = if *cover.get() {
        (ImageFit::Cover, "to register")
    } else {
        (ImageFit::Contain, "fill in")
    };
    view! {
        <Column gap={8.0}>
            <Image src="/assets/preview/press.png" accessible_name="Illustration of the print" height={122.0} fit={mode}/>
            <Button key={fit} action={fit} label={label}/>
        </Column>
    }
}
```

**בדיקת השינויים**

בדוק את המשאבים הלא זמינים ואת הטקסט הארוך סביב התמונה.

[תיעוד הדוגמה](/he/components/image/)

## בדקו את התוצאה

בדוק טקסט ארוך, רשימות, עיבוד קישורים, תכונות בלתי צפויות ו-RTL.

## במה FFCrate תומך

מודל ה-Cookie של הדפדפן ו-Rers React Native הרישום אינם משוחזרים באופן אוטומטי.

[תיעוד FFCrate](/he/api/#ffcrate-html) · [מקור ראשוני](https://meliorence.github.io/react-native-render-html/)
