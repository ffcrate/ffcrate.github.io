# WinUI / Windows App App SDK → FFCrate

הסבו חלון או דף WinUI. השאירו את ההפעלה והאריזה של Windows במארח.

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `WinUI XAML, x:Bind, ItemsRepeater` | Node, View!, קו |
| `AppWindow, Window, ExtendsContentIntoTitleBar` | שם הסרטון: WindowSpec and Title Bar |
| `AutomationPeer, FocusManager` | Node and ElementRef Semantics |
| `AppInstance, protocol activation, Package identity` | `DeepLinks, host lifecycle, packaging` |

## הסבת התכונה

להעביר מסך אחד לאותה נתוני קלט.

### אלמנטים, x:Bind ו-Data טמפל

Pass a title and an urgent flag. Both rows show the title and add Urgent only when the flag is true.

```xaml
<StackPanel xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
            Orientation="Horizontal" Spacing="8">
  <TextBlock Text="{Binding Title}" />
  <TextBlock Text="Urgent" Visibility="{Binding BadgeVisibility}" />
</StackPanel>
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

### Windows , AppWindow וכותרת Bar

הזיזו את המיקום, מודים, chrome ואזורים אינטראקטיביים של ה- cap. להתאים את הזמינות של הכפתורים וגרור וירידה באזור.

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

דרגו את החלון ובדקו את המיקסום/חזרה מהמקלדת.

[תיעוד הדוגמה](/he/libraries/desktop/)

### תפקידים, פעולה והתמקדות

שמור את התפקיד של האלמנט, שם, פעולות זמינות והתמקדות. עבור דף מוטבע, לבדוק בנפרד את המעבר בין עץ וסצינה.

`use_element_ref.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn form(cx: &mut Scope<'_>) -> Node {
    let field = use_element_ref();
    let focus = on_press(|event| {
        field.focus(event.commands);
        field.select_all(event.commands);
    });
    view! {
        <View class="gap-2">
            <Input reference={field} placeholder="Order code" />
            <Button action={focus} label="Select code" />
        </View>
    }
}
```

**בדיקת השינויים**

מצא את השדה באמצעות UI אוטומציה ולבצע את פעולת המיקוד.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

### מחזור חיים, פעילות ו-MSIX

לעבד את ההפעלה של מקרים פתוחים וסגורים. לרשום את הפרוטוקול בשיטת המשלוח שנבחר ולבדוק את הגרסה של החבילה.

`host_command.rs`

```rust
enum Command {
    OpenOrder(u64),
    Cancel,
}

fn decode(name: &str, payload: &str) -> Option<Command> {
    match name {
        "open-order" => Some(Command::OpenOrder(payload.parse().ok()?)),
        "cancel" if payload.is_empty() => Some(Command::Cancel),
        _ => None,
    }
}
```

**בדיקת השינויים**

פתח קישור אחד לשתי המדינות של התהליך, ולאחר מכן לבדוק את העדכון.

8,662 GitHub - כוכב WinUI כמו 2026-12-04. [מקור אינדיקטור](https://github.com/microsoft/microsoft-ui-xaml)

## השוואה ל־FFCrate

### Interface and OS

#### `WinUI / Windows App SDK`

WinUI 3 מספק שליטה Windows Native Windows App SDK אינטגרציה.

[תיעוד הפרויקט](https://learn.microsoft.com/en-us/windows/apps/winui/winui3/)

#### FFCrate

FFCrate מיישמת עץ Rust משותף עבור macOS , Windows , iOS , Android ו- Web. Windows מחבר חלון, MSIX, הפעלה ו- UI אוטומציה לזירה.

[תיעוד FFCrate](/he/libraries/desktop/)

### אספקה והפעלה חיצונית

#### `WinUI / Windows App SDK`

Windows App SDK מספק מנגנוני הפעלה ומחברת אותם לזהות החבילה.

[תיעוד הפרויקט](https://learn.microsoft.com/en-us/windows/apps/develop/windows-integration/integrate-sharesheet-receive)

#### FFCrate

FFCrate מאפשר מודל אחד לבצע פקודות חלון, לקבל קישור עמוק ולקבל נתונים של Share Target. הגדרות מערכת להישאר ב Windows.

[תיעוד FFCrate](/he/api/#ffcrate-share)

## תעדו את ההתנהגות המקורית

Find XAML איים, תבניות מותאמות אישית, AppInstance, MSIX הפעלה, WindowId, ובקרות זמינות באמצעות UIA.

## הסבת התצוגה

הזיזו את החלון ואת הפקודות הבסיסיות ליישומים / צ'אטן עבור משטחים מקומיים קיימים, לבדוק עבור Embedded ואירוע שידור מהבעלים HWND.

## נתונים ומארח

שמור את זהות החבילה ואת פורמט הנתונים.הזיז הפעלה ו Share Target יחד עם התפקידים המתבטאים והסמליים של עץ FFCrate.

## השוו בין שתי הגרסאות

הפעל את העדכון MSIX, פתוח מ Share Sheet, למקד את Narrator, DPI שונים להשיק מקרה שני.

[תיעוד הפרויקט](https://learn.microsoft.com/en-us/windows/apps/winui/)

## ספריות וכלים

- [SQLite](/he/migrate/winui/sqlite/index.md)
- [sqlite-net-pcl](/he/migrate/winui/sqlite-net/index.md)
- [הקהילה Toolkit.Mvm / Maui](/he/migrate/winui/community-toolkit/index.md)
- [Windows Community Toolkit](/he/migrate/winui/winui-community-toolkit/index.md)
- [Microsoft Edge WebView2](/he/migrate/winui/webview2/index.md)
