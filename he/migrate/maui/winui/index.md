# WinUI / Windows App App SDK → FFCrate

SDK צריך מתאם

8,662 GitHub - כוכב WinUI כמו 2026-12-04. [מקור אינדיקטור](https://github.com/microsoft/microsoft-ui-xaml)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `AppWindow, TitleBar, DesktopWindowXamlSource` | שם הסרטון: WindowSpec and Title Bar |
| `DependencyProperty, AutomationPeer` | Node, Properties and Semantic Actions |

## הסבת התכונה

הזיזו את הפקדים הדרושים XAML ואת המטפלים לסצנות סצנות, MSIX, הודעות ופלטפורמה HWND אינטגרציה בכריכה משותפת.

### חלון ו chrome

העברת אזור והוראות החלון. איי XAML עם קלט משלך לשמור על פני השטח הילידים בנפרד.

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

Check גרור ו- zoom בין תצוגות.

[תיעוד הדוגמה](/he/libraries/desktop/)

### בקרה ואוטומציה

ציין את השם, התפקיד, והפקדה המתאימה של FFCrate . Compulsory Focus Zone מבצעים באמצעות ElementRef.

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

בדוק את הנרטור ולהתמקד לאחר הסרת הפריט.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

## בדקו את התוצאה

בדוק Share Target ו- Deep Link at Cold Start, Narrator, DPI, Full Screen Mode.

## במה FFCrate תומך

Windows מערכת API משתמשים ב-Switchaging. WinUI Control ואיי XAML אינם מיובאים.

[תיעוד FFCrate](/he/libraries/desktop/) · [מקור ראשוני](https://learn.microsoft.com/en-us/windows/apps/winui/)
