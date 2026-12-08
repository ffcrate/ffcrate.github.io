# FFCrate

הסבו כריכות XAML וסגנונות משאבים של מסך ובדקו אותו בכל יעד למחשב.

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `.axaml, DataTemplate, UserControl` | Node, View |
| `ReactiveCommand, WhenAnyValue` | `use_effect, State, StoreSignal` |
| `Styles, :pointerover, Grid` | הצג, שיעורים!, תפקידים צבע |
| `ApplicationLifetime, TopLevel` | חלונותSpec, מתאם פלטפורמה |

## הסבת התכונה

להעביר מסך אחד לאותה נתוני קלט.

### AXAML, תבניות ובקרה

Receive the same short list of records with id and title. Give each row its record ID where the UI API takes a key.

```xaml
<ItemsControl xmlns="https://github.com/avaloniaui" ItemsSource="{Binding Orders}">
  <ItemsControl.ItemTemplate>
    <DataTemplate><TextBlock Text="{Binding Title}"/></DataTemplate>
  </ItemsControl.ItemTemplate>
</ItemsControl>
```

`order_rows.rs`

```rust
use ffcrate::{Node, view};

fn orders(rows: &[(u64, &str)]) -> Node {
    let rows = rows
        .iter()
        .map(|&(id, title)| view! { <Text key={id} text={title}/> });
    view! { <View>{rows}</View> }
}
```

**בדיקת השינויים**

Reorder two records with the same title and check that their identities stay distinct.

### ReactiveUI וצוותים

לקבוע את התמונה שאתה רואה, את הזכאות של הפקודה, ואת הזמן של ניקוי. לדחוף את העדכון רק לאחר שאתה משנה את המקור.

`use_sync_external_store.rs`

```rust
use ffcrate::{
    Node, component,
    hooks::{Scope, StoreSignal},
    view,
};
use std::cell::{Cell, RefCell};

thread_local! {
    static REVISION: Cell<u32> = const { Cell::new(0) };
    static LISTENER: RefCell<Option<StoreSignal>> = const { RefCell::new(None) };
}

// A single subscription for this example. Use a listener map for multiple mounts.
#[component]
fn status(cx: &mut Scope<'_>) -> Node {
    let revision = use_sync_external_store(
        (),
        |signal| {
            LISTENER.with_borrow_mut(|listener| *listener = Some(signal));
            Box::new(|| LISTENER.with_borrow_mut(|listener| *listener = None))
        },
        || REVISION.get(),
        || 0,
    );
    let refresh = on_press(|_| {
        REVISION.set(REVISION.get().saturating_add(1));
        LISTENER.with_borrow(|listener| {
            if let Some(signal) = listener {
                signal.notify();
            }
        });
    });
    view! { <Button action={refresh} label={format!("Revision {revision}")} /> }
}
```

**בדיקת השינויים**

בדוק שני מנויים ושחרור אחד כאשר הוא עוזב.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

### סגנונות, פסאודו-classes and Indentations

להחליף בוחרים עם אפשרויות מפורשות ושיעורים. עבור צבעים, להשתמש בתפקידים סמנטיים כדי לשמור על נושאים.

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

Check, Focus and system Change Light Theme.

[תיעוד הדוגמה](/he/libraries/theme/)

### חלונות מארחים ומריצה פלטפורמה

הפיצוי של ההשקה ל- FFCrate תקפים לפני המעבר, תכונות מערכת, DPI, והתמיכה הנגישות ב-Fort OS.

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

בדוק את סגירת חלון הילד ואת הדוגמה המרכזית הפעילה הנותרים.

[תיעוד הדוגמה](/he/libraries/desktop/)

31912 כוכבי GitHub ב 2026-12-04. [מקור אינדיקטור](https://github.com/AvaloniaUI/Avalonia)

## השוואה ל־FFCrate

### מרק על מארחים שונים

#### `Avalonia`

Avalonia משתמשת ב- XAML, עיגוןים ותבניות ל- cross-platform UI.

[תיעוד הפרויקט](https://docs.avaloniaui.net/)

#### FFCrate

FFCrate מתאר את המצגת של פונקציות Rust ואת השקפה מאקרו!, הפרדת המודל והמארח. Web מארחת תפוקות אלמנטים DOM סינתטיים עבור אותו Nde.

[תיעוד FFCrate](/he/libraries/core/)

### מצב פתיחה ושיקום

#### `Avalonia`

Avalonia מקשרת את מצב המסך והדימויים של הילד באמצעות תבניות ונכסים.

[תיעוד הפרויקט](https://docs.avaloniaui.net/docs/basics/data/data-binding/)

#### FFCrate

ב- FFCrate, ניתן לאחסן את המדינה על ידי תוואי, ועורך נפרד עם GlobalId יכול לעבור בין השכבה לבין סימון קוליין.

[תיעוד FFCrate](/he/components/portal/)

## תעדו את ההתנהגות המקורית

מארק סטיילס / טמפלטרוקו, IdataTemplate, Dispatcher ולינוקס, macOS , Windows , iOS , Android , פלטפורמות אינטרנט.

## הסבת התצוגה

להפוך את ViewModel לצילומים ופעולות, מאגרי משאבים לתוך אסימונים. תרגם רשימות/מנדו לתוך Node. בחר מארח טייס עבור פלטפורמות הפרויקט בפועל.

## נתונים ומארח

להפוך את הגבולות של שירותי ReactiveUI ומערכת ברורים, להשאיר את הקוד C# מאחורי הפרוטוקול במידת הצורך, ומסכים על הרחבות סקיה וסטנדרטי הבדיקה שלהם.

## השוו בין שתי הגרסאות

השווה בין מסלול מיקוד ולוחם, קלט טקסט ו-UI ירו בנפרד על מארחי Native ואינטרנט.

[תיעוד הפרויקט](https://docs.avaloniaui.net/)

## ספריות וכלים

- [ReactiveUI](/he/migrate/avalonia/reactiveui/index.md)
- [SkiaSharp](/he/migrate/avalonia/skia-sharp/index.md)
- [הקהילה Toolkit.Mvm / Maui](/he/migrate/avalonia/community-toolkit/index.md)
- [FluentAvalonia](/he/migrate/avalonia/fluentavalonia/index.md)
- [Microsoft Edge WebView2](/he/migrate/avalonia/webview2/index.md)
- [לינוקס שולחן העבודה](/he/migrate/avalonia/wayland/index.md)
