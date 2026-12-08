# FFCrate

העבירו לוח אחד במצב מיידי לסצנה עם פעולות מפורשות ומפתחות פקדים יציבים.

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `Ui::vertical, ui.label, response.clicked` | Node, Scene::view וסצנות: |
| `Id, Memory, persistent state` | Scope::use_state ומפתחות יציבים |
| `CentralPanel, Grid, ScrollArea` | `View, ScrollView, ffcrate-table` |
| `Painter, Shape, paint callback` | `Vector/Canvas, ffcrate-graphics` |
| `eframe::App, winit Window, EventLoop` | שולחן עבודה: יישום וחלון |

## הסבת התכונה

להעביר מסך אחד לאותה נתוני קלט.

### בנייה של בני אדם ומכשולים מפורשים

Render the current count, increment with Add and return to zero with Reset. The actions mutate the count owned by this screen.

```rust
fn counter(ui: &mut egui::Ui, count: &mut u32) {
    ui.label(format!("Count {count}"));
    if ui.button("Add").clicked() { *count = count.saturating_add(1); }
    if ui.button("Reset").clicked() { *count = 0; }
}
```

`two_button_counter.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn counter_with_reset(cx: &mut Scope<'_>) -> Node {
    let count = use_state(|| 0u32);
    let add = on_press(|e| count.update(e, |count| count.saturating_add(1)));
    let reset = on_press(|e| count.set(e, 0));
    view! {
        <View>
            <Text text={format!("Count {}", count.get())}/>
            <Button action={add} label="Add"/>
            <Button action={reset} label="Reset"/>
        </View>
    }
}
```

**בדיקת השינויים**

Press Add twice, then Reset. The counter shows 2 and then 0.

### סטטוס ומזהה

בחר את מצב הכלי ואת הפרמטרים הקבועים.אחסן את ערך הזמן ב- Scope. שמור את התמונות להחלמה בפורמט משלך.

`use_state.rs`

```rust
use ffcrate::{Node, component, view};

#[component]
fn counter() -> Node {
    let count = use_state(|| 0_u32);
    let add = on_press(|event| {
        count.update(event, |value| value.saturating_add(1));
    });
    view! { <Button action={add} label={format!("Count {}", count.get())} /> }
}
```

**בדיקת השינויים**

Duplicate את הפאנל ובדוק את הסטטוס העצמאי של המקרים.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

### לוח, Scrollarea ושולחן

הזיזו את הגבולות של הלוחות, את גובה השורות, ואת הסטטוס הממיין של שולחנות גדולים נשפטים על ידי שורות גלויות ומגילה.

`table.rs`

```rust
use ffcrate::{Node, Track, component, hooks::Scope, view};
use ffcrate_table::{Column, Date, DateRange, Table};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let single_day = use_state(|| false);
    let filter = on_press(|e| single_day.update(e, |value| !value));
    let at = |day| Date::new(2026, 11, day).unwrap();
    let rows = [(1_u64, at(20), 880_u32), (2, at(21), 720), (3, at(22), 946)];
    type Row = (u64, Date, u32);
    let columns = |project: fn(&Row) -> Node, output: fn(&Row) -> Node| {
        [
            Column::new("project", "Project", Track::Pixels(90.0), project),
            Column::new("total", "Completed", Track::Fr(1.0), output),
        ]
    };
    let end = if *single_day.get() {
        "2026-11-20"
    } else {
        "2026-11-22"
    };
    let range = DateRange::parse("2026-11-20", end).unwrap();
    let count = rows.iter().filter(|row| range.contains(row.1)).count();
    let caption = format!("Entries in period: {count}");

    let columns = columns(
        |row| view! { <Text text={format!("№{}", row.0)}/> },
        |row| view! { <Text text={format!("{} items", row.2)}/> },
    );
    view! {
        <Column gap={8.0}>
            <Text text={caption}/>
            <Button key={filter} action={filter} label="One day / three days"/>
            <Table key={25} label="Projects" columns={&columns} rows={&rows} row_id={|row| row.0}
                   period={(range, |row| row.1)} height={140.0}/>
        </Column>
    }
}
```

**בדיקת השינויים**

משנה את רוחב החלון ולמיין את השולחן עם מסנן פעיל.

[תיעוד הדוגמה](/he/libraries/table/)

### ציור ושטח עצמאי

לתרגם את הסמל ואת הגיאומטריה סטטית בנפרד מן המעבר GPU.אם ה- callback שואב מרקמים wgpu, לעצב משטח מארח עם מחזור חיים ברור.

`icon.rs`

```rust
use crate::ControlIcon;
use ffcrate::{Align, ColorRole, IconSize, Node, hooks::Scope, view};

fn icon(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Row align={Align::Center} gap={8.0}>
            <Icon glyph={ControlIcon::Checkmark} icon_size={IconSize::L} color_role={ColorRole::Positive}/>
            <Text text="Project ready"/>
        </Row>
    }
}
```

**בדיקת השינויים**

השווה את היקף ה-DPI וניתוק את עלות הציור מהחישוב הנתונים.

[תיעוד הדוגמה](/he/components/icon/)

### Embedding, חלונות ואירועים

הגדרת בעל לולאה אירוע, מקור DPI ומעמד החלון.על מארח חלון אחר, תמיכה בפלטפורמת הסימון לפני החלפתו.

`desktop.rs`

```rust
use ffcrate::{GlobalId, Node, WindowSpec, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let presented = use_state(|| false);
    let toggle = on_press(|e| presented.update(e, |value| !value));
    let spec = WindowSpec::new("Project inspector", "inspector", 520, 370).custom_chrome(true);

    let window = if *presented.get() {
        view! {
            <Dialog id={GlobalId::new(36)} title={spec.title} on_dismiss={toggle}>
                <Text text={format!("{} × {} · /{}", spec.width, spec.height, spec.route)}/>
            </Dialog>
        }
    } else {
        view! { <Spacer/> }
    };
    view! {
        <Column gap={9.0}>
            <Text text="Secondary window route: inspector" wrap={true}/>
            <Button key={toggle} action={toggle} label="Show window"/>
            {window}
        </Column>
    }
}
```

**בדיקת השינויים**

רול, לשחזר ולפתוח חלון שני עם השם הנכון והתמקד.

[תיעוד הדוגמה](/he/libraries/desktop/)

32,637 כוכבי GitHub ב 2026-12-04. [מקור אינדיקטור](https://github.com/emilk/egui)

## השוואה ל־FFCrate

### מעגל החיים Interface Life Cycle

#### `egui`

אגי בונה את UI במצב מיידי ומקשר את הזיכרון הפנימי של וידג'ט ל-Id שלה.

[תיעוד הפרויקט](https://github.com/emilk/egui)

#### FFCrate

FFCrate מארגן מפתחות, מדינה מותאמת וממחזור חיים בעץ מוחזק, למשל, עורך שומר על המדינה ומתמקד כאשר מועבר דרך פורטל.

[תיעוד FFCrate](/he/components/portal/)

### ממשק הדפדפן

#### `egui`

egui משתמשת eframe כדי להפעיל יישום בסביבה Native או באינטרנט.

[תיעוד הפרויקט](https://docs.rs/eframe/latest/eframe/)

#### FFCrate

FFCrate יכול לייצר HTML סולניטי, DOMhydrate, ולהשתמש בצורות דפדפן.סיפור אחד מנהל קישור סצנות ספציפיות למארח יליד.

[תיעוד FFCrate](/he/libraries/web/)

## תעדו את ההתנהגות המקורית

מצא את כל מקורות Id, מסגרת תלות קלט, שיחות צבע ידניות, egui:: מזכר, ו Ctrl /Command Listening.

## הסבת התצוגה

Rewrite CentralPanel ו- SidePanel כתצוגה יציבה/CollapsibleSidebar, גלריות כמו FlashList. for Drawing, disa להרכיב צורה, יבול, קואורדינטות ומופעל על ידי שכבות Canvas.

## נתונים ומארח

שמור את הנתונים הסידוריים והכניסו את העומס החוזר בטביעת אירוע עצמאית.אל תאחסן את מודל התחום בתוך התגובה הזמנית או את מדד המיתרים הנוכחי.

## השוו בין שתי הגרסאות

השווה את המקלדת, DPI וחלון כאשר הם מעבירים, מפנטנים גרפי גדול ומשחזרים נתונים שנשמרו לאחר עדכון.

[תיעוד הפרויקט](https://github.com/emilk/egui)

## ספריות וכלים

- [wgpu](/he/migrate/egui/wgpu/index.md)
- [מנצח](/he/migrate/egui/winit/index.md)
- [embedded-graphics](/he/migrate/egui/embedded-graphics/index.md)
- [RIVE](/he/migrate/egui/rive/index.md)
- [egui_plot](/he/migrate/egui/egui-plot/index.md)
- [המונחים](/he/migrate/egui/eframe/index.md)
- [egui_extras](/he/migrate/egui/egui-extras/index.md)
- [Embedded Slint / גרפיקה מוטבעת](/he/migrate/egui/embedded/index.md)
