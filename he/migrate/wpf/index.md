# FFCrate

הסבו תצוגת XAML והשוו כריכות, פקודות ואימות.

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `UserControl, DataTemplate, ItemsControl` | Node, View!, קו |
| `DataContext, ICommand, INotifyPropertyChanged` | `Scene::update, StoreSignal, Context` |
| `ResourceDictionary, Grid, Adorner` | `View, grid, ColorRole, Layer` |
| `Window, Dispatcher, AutomationPeer` | WindowSpec, Events and Node Semantics |

## הסבת התכונה

להעביר מסך אחד לאותה נתוני קלט.

### XAML ו-Datatemplate

Receive the same short list of records with id and title. Give each row its record ID where the UI API takes a key.

```xaml
<ItemsControl xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
              ItemsSource="{Binding Orders}">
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

### עקבו אחרי ICommand and ViewModel

ערכים נבחרים של ViewModel במודל, CanExecute בחישוב הזמינות, ונכסים השתנו במנוי.

`reducer.rs`

```rust
use ffcrate::{Action, ActionKind, Model, Node, Scene, View, WindowCommand, view};

const ADD: u64 = 10;
const RESET: u64 = 11;
struct Counter;

impl Scene for Counter {
    fn view(&self, model: &Model, _: &View) -> Node {
        let count = model.get("count").parse::<u32>().unwrap_or_default();
        view! {
            <View class="p-6 gap-4 bg-canvas">
                <Text class="text-2xl text-primary" text={format!("Count {count}")} />
                <Button action={ADD} label="Add" />
                <Button action={RESET} label="Reset" />
            </View>
        }
    }

    fn update(&self, model: &mut Model, action: &Action, _: &mut Vec<WindowCommand>) {
        let current = model.get("count").parse::<u32>().unwrap_or_default();
        let next = match (action.kind, action.id) {
            (ActionKind::Press, ADD) => current.saturating_add(1),
            (ActionKind::Press, RESET) => 0,
            _ => return,
        };
        model.set("count", next.to_string());
    }
}
```

**בדיקת השינויים**

עבור אותו מודל, לבדוק את זה אפשרי ופעולה חזותית עם אותו כלל.

### משאבים, גריידי ודורנרים

להעביר משאבים לתוך אסימונים ואת כללי הפריסה. Adorner, אשר נמדד יחסית הפריט, לבטא את השכבה המכוונת.

`layout.rs`

```rust
use ffcrate::{ColorRole, Node, Track, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let wide = use_state(|| true);
    let toggle = on_press(|e| wide.update(e, |value| !value));
    let columns = if *wide.get() {
        vec![Track::Pixels(108.0), Track::Fr(1.0)]
    } else {
        vec![Track::Fr(1.0)]
    };

    view! {
        <Column gap={12.0}>
            <Grid columns={columns} gap={8.0}>

                <Text text="Project Atlas" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Design" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Project Nova" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Research" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
            </Grid>
            <Button key={toggle} action={toggle} label="Change column count"/>
        </Column>
    }
}
```

**בדיקת השינויים**

לבדוק את שני הנושאים, את DPI ואת הנראות של השכבה מעל המסגרת.

[תיעוד הדוגמה](/he/libraries/layout/)

### Windows, Dispatcher ו- UI אוטומציה

שלח חלונות ופקודות דרך המארח סיפקו בנפרד לבדוק תפקידים ולהתמקד עם Windows UI אוטומציה.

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

Test Cold Start, Modal Husband, Tab ו-

[תיעוד הדוגמה](/he/libraries/desktop/)

7773 GitHub כוכבים ב 2026-12-04. [מקור אינדיקטור](https://github.com/dotnet/wpf)

## השוואה ל־FFCrate

### מודל וממשק

#### `WPF`

WPF מקשר את תבניות XAML לפקודות ומחייב Windows.

[תיעוד הפרויקט](https://learn.microsoft.com/en-us/dotnet/desktop/wpf/overview/)

#### FFCrate

FFCrate מתאר את המדינה ואת הפעולות ב Rust, ולאחר מכן משתמש עץ משותף עבור Windows ומארחים אחרים. at the Scene, באפשרותך לבדוק את התגובה לפקודות ב- Testkit.

[תיעוד FFCrate](/he/libraries/core/)

### Windows ומסמכים

#### `WPF`

WPF משלב חלון Native, הדפסה ו- Windows אינטראקציות שולחניות.

[תיעוד הפרויקט](https://learn.microsoft.com/en-us/dotnet/desktop/wpf/windows/)

#### FFCrate

FFCrate מוסיף את פקודות החלון שלה, בר הכותרת ובקרת האירוע.המסך המשותף יכול להשתמש במסמכים מערכתיים, הדפסה ו- incoming Share Target באמצעות חבילות FFCrate.

[תיעוד FFCrate](/he/libraries/desktop/)

## תעדו את ההתנהגות המקורית

להסיר IdataErrorInfo, ICommand, ObservableCollection, וירטואלי לוחות, Dispatcher ו מותאם אישית UI אוטומציה ספק.

## הסבת התצוגה

לתרגם את הTemplate ל- Node פונקציות, שולחן ל- ffcrate-table עם זהות יציבה, פקודות לפעולה. Leave the Window with HWND למארח הישן עד שתבדוק את הנמל.

## נתונים ומארח

שימוש בחוזה HTTP / IPC דומיין. Match ViewModel מנויים במודל הסצנה.ספריות בין-מעבד מתחברות בצד היישום.

## השוו בין שתי הגרסאות

בדוק את אוטומציה UI, מספר רב של מסך DPI, הזמנת הכרטיסייה, קלט מספר מקומי, וטבלה גדולה מיון.

[תיעוד הפרויקט](https://learn.microsoft.com/en-us/dotnet/desktop/wpf/overview/)

## ספריות וכלים

- [SQLite](/he/migrate/wpf/sqlite/index.md)
- [מאהאפים](/he/migrate/wpf/mahapps/index.md)
- [WinUI / Windows App SDK](/he/migrate/wpf/winui/index.md)
- [SkiaSharp](/he/migrate/wpf/skia-sharp/index.md)
- [sqlite-net-pcl](/he/migrate/wpf/sqlite-net/index.md)
- [הקהילה Toolkit.Mvm / Maui](/he/migrate/wpf/community-toolkit/index.md)
- [Microsoft Edge WebView2](/he/migrate/wpf/webview2/index.md)
