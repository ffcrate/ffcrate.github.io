# מארח שולחן העבודה

פתחו חלונות מקומיים, הגדירו שורת כותרת מותאמת והציגו פקדים בסרגל התפריטים או באזור ההודעות.

macOS - Windows .

מארחי AppKit ו־Win32 פותחים כמה חלונות, בוחרים קבצים בדיאלוגי מערכת, קוראים מהלוח ורושמים גופנים מותאמים.

`MenuBarExtra` פותח לוח FFCrate מסרגל התפריטים או מאזור ההודעות. `Worker` יכול להמשיך כשהחלונות סגורים.

## התחלה מהירה

macOS או Windows · מן השורש של המאגר

```sh
cargo run --locked --offline -p ffcrate-gallery
```

בדף העבודה, פתח את החלון השני, בדוק את תפריט הקשר ואת מצב המסך המלא.

## JSX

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

## שימוש

```rust
use ffcrate::{ColorRole, GlobalId, Node, WindowSpec, component, hooks::Scope, view};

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
        <Column background_role={ColorRole::Surface} padding={9.0}>
            <Button key={toggle} action={toggle} label="WindowSpec preview"/>
            {window}
        </Column>
    }
}
```

## Rust API

### המארח והחלון

- [`Application`](/api/rust/ffcrate/desktop/struct.Application.html) מתחיל ושומר על חלונות והוראות ילידים.
- [`WindowSpec`](/api/rust/ffcrate/struct.WindowSpec.html) מפרט את המסלול, הגודל והעיצוב של החלון.
- מערכת יישומים [`WindowCommand`](/api/rust/ffcrate/enum.WindowCommand.html) פקודות וחלונות.
- [`WindowControl`](/api/rust/ffcrate/enum.WindowControl.html) - הפעולה של כפתור עיצוב המערכת.

### שירותי מערכת

- [`MenuBarExtra`](/api/rust/ffcrate/desktop/struct.MenuBarExtra.html) - רכיב סטטוס ופאנל הפופ-אפ.
- [`Worker`](/api/rust/ffcrate/desktop/struct.Worker.html) - עבודה תקופתית רקע.
- [`FileDialog`](/api/rust/ffcrate/struct.FileDialog.html) הגדרות עבור בחירת קבצים.

## הגבלות

- פקודות AppKit ו- Win32 מבצעים מארח מקומי. גיאומטריה ומצב סצנה ניתן לראות מראש ב Canvas-preview.
