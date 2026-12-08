# GTK - FFCrate

הסבו תצוגת GTK ובדקו פעולות, מיקוד מקלדת ובחירה ברשימה.

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `GtkBuilder, GtkWidget, GSignal` | `View, Rust Node, Action` |
| `GLib MainContext, Idle, GTask` | Worklet ו- Team Line |
| `GListModel, GtkListItemFactory, SelectionModel` | VirtualRows, להקליט מפתח |
| `AdwApplicationWindow, GtkSettings` | `WindowSpec, ColorRole, host adapter` |

## הסבת התכונה

להעביר מסך אחד לאותה נתוני קלט.

### ויטמינים, תכונות וסימנים

Pass a title and an urgent flag. Both rows show the title and add Urgent only when the flag is true.

```rust
use gtk4 as gtk;
use gtk::prelude::*;

fn order_row(title: &str, urgent: bool) -> gtk::Box {
    let row = gtk::Box::new(gtk::Orientation::Horizontal, 8);
    row.append(&gtk::Label::new(Some(title)));
    if urgent { row.append(&gtk::Label::new(Some("Urgent"))); }
    row
}
```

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

**בדיקת השינויים**

Toggle the flag and keep the enclosing row identity unchanged.

### המונחים: Asynchrony

שמור את תוחלת החיים של המתאם הילידים במחזור שלה, והגשר משדר את התוצאה לזירה באמצעות אירוע ייעודי.

`worklets.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

// Register the worker implementation under this ID in the host.
const PROGRAM: u64 = 39_202;

#[component]
fn calculate(cx: &mut Scope<'_>) -> Node {
    let status = use_state(|| "Idle".to_owned());
    let worker = use_worklet(PROGRAM);
    let run = on_press(|event| {
        status.set(event, "Running".to_owned());
        worker.spawn(event);
        worker.run(event, "48");
    });
    let cancel = on_press(|event| worker.cancel(event));
    cx.on_worklet(&worker, |event| match event.action.kind {
        ActionKind::WorkletProgress
        | ActionKind::WorkletSucceeded
        | ActionKind::WorkletFailed => status.set(event, event.action.value.clone()),
        ActionKind::WorkletCancelled => status.set(event, "Cancelled".to_owned()),
        _ => {}
    });
    view! {
        <View class="gap-2">
            <Text text={status.get()} />
            <Row class="gap-2">
                <Button action={run} label="Calculate" />
                <Button action={cancel} label="Cancel" />
            </Row>
        </View>
    }
}
```

**בדיקת השינויים**

סוגר את החלון לפני השלמת המשימה, לבדוק ביטול.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

### ListView, מפעלים ובחירת

לשכתב בנפרד את מפעל הקו ואת מודל הבחירה.

`virtual_rows.rs`

```rust
use ffcrate::{Node, hooks::Scope, view};

fn virtual_rows(_cx: &mut Scope<'_>) -> Node {
    let rows: Vec<_> = (1..=40)
        .map(|i| {
            view! {
                <Row padding={6.0} gap={14.0}>
                    <Text text={format!("Entry {i:02}")}/>
                    <Text text={format!("{} items", 300 + i * 8)}/>
                </Row>
            }
        })
        .collect();
    view! { <VirtualRows key={14} height={161.0} row_height={32.0} overscan={3}>{rows}</VirtualRows> }
}
```

**בדיקת השינויים**

בעת מיון, אותו שיא מודגש, ואת הגלול נשאר בטווח החדש.

[תיעוד הדוגמה](/he/components/virtual-rows/)

### Libadwaita, נושאים ומארחים

לעבור אסימונים וגדלים, לבדוק את מארח המערכת של פלטפורמת היעד. עבור אינטגרציה לינוקס הנדרשת, לקבוע גבול ואימות לולאה אירוע.

`theme.rs`

```rust
use ffcrate::{ColorRole, Node, Theme, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let dark = use_state(|| false);
    let toggle = on_press(|e| dark.update(e, |value| !value));
    let theme = if *dark.get() {
        Theme::Dark
    } else {
        Theme::Light
    };

    view! {
        <Column theme={theme} padding={15.0} gap={9.0} radius={10.0}
                background_role={ColorRole::Surface}>
            <Text text="Project ready" color_role={ColorRole::Positive}/>
            <Button key={toggle} action={toggle} label="Switch panel theme"/>
        </Column>
    }
}
```

**בדיקת השינויים**

על מארח נתמך, לעבור את הנושא וחזר על בדיקת גודל החלון.

[תיעוד הדוגמה](/he/libraries/theme/)

1,719 GitHub: GTK Mirror Stars at 2026-12-04. [מקור אינדיקטור](https://github.com/GNOME/gtk)

## השוואה ל־FFCrate

### התפתחויות Interface

#### `GTK`

GTK משתמשת בתכונות וסימנים, פריסות ומחזורי אירוע מערכת.

[תיעוד הפרויקט](https://docs.gtk.org/gtk4/)

#### FFCrate

FFCrate בונה חלון מקורי או DOM מ- Rust nodes.מערכת שייכת למארח, וניתן לשחזר את סדר המסך ללא מערכת ההפעלה ב- Testkit.

[תיעוד FFCrate](/he/libraries/core/)

### רכיבים הסתגלות

#### `GTK`

Libadwaita בונה מסך GTK מותאם עם מוסכמות חזותיות מוגדרות.

[תיעוד הפרויקט](https://gnome.pages.gitlab.gnome.org/libadwaita/doc/main/)

#### FFCrate

FFCrate משלב נושאים, פריסה ושכבות פופאפ לרכיבים משותפים. קבוצה אחת של אסימונים עובדת כאשר אתה מעביר מסך משולחן עבודה למארח נייד או דפדפן.

[תיעוד FFCrate](/he/libraries/theme/)

## תעדו את ההתנהגות המקורית

זיהוי תכונות GObject, פעולות, .ui/.gresource, ההקשר הראשי של GLib, ו- Wayland/X11/portalתלויות.

## הסבת התצוגה

עבור הטייס, השתמש FFCrate - נתמך המארח, כלי חיוג מחדש, אותות ו- ListModel. הפיילוט באינטרנט יכול להציל את המוצר GTK ללינוקס במהלך ההעברה.

## נתונים ומארח

Re-tach מנויים כבדים לאירועים של הבעלים.חסוך את הרישום של המערכת והגדרות לינוקס מאותו תהליך בעת העברת המסך.

## השוו בין שתי הגרסאות

בהשוואה לעריכה דו-צדדית, A11y לרישום, איסוף קבצים והפעלה מחדש של העבודה.על לינוקס, לתקן דרישות תלויות מארחות.

[תיעוד הפרויקט](https://docs.gtk.org/gtk4/)

## ספריות וכלים

- [Playwright](/he/migrate/gtk/playwright/index.md)
- [SQLite](/he/migrate/gtk/sqlite/index.md)
- [GStreamer](/he/migrate/gtk/gstreamer/index.md)
- [gtk-rs](/he/migrate/gtk/gtk-rs/index.md)
- [GLib / GOBject](/he/migrate/gtk/glib/index.md)
- [המונחים:](/he/migrate/gtk/libadwaita/index.md)
- [לינוקס שולחן העבודה](/he/migrate/gtk/wayland/index.md)
