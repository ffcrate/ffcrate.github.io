# תצוגה מקדימה לפי מכשיר

בדקו פריסה, קלט ואזורים בטוחים בתצוגת דפדפן עם פרופילים של macOS,‏ Windows,‏ iOS ו־Android.

פלטפורמות - פרופילים של macOS , Windows , iOS ו Android .

התצוגה המקדימה ב־Wasm מריצה את הסצנה ומציירת ב־Canvas. הפרופיל מספק מידות ושוליים של אזור בטוח.

נסו כפתורים, גלילה, טקסט ומחוות בדפדפן. בדקו שירותי מערכת וציור מקומי במכשיר היעד.

## התחלה מהירה

Rust wasm32-unknown-unknown · מתוך רשימת שורשים

```sh
./scripts/build-docs.sh
```

פתח /preview/ על שרת המסמכים. Select המקום, הפרופיל וההתייחסות.

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};
use ffcrate_preview::{Device, Orientation};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let landscape = use_state(|| false);
    let rotate = on_press(|e| landscape.update(e, |value| !value));
    let orientation = if *landscape.get() {
        Orientation::Landscape
    } else {
        Orientation::Portrait
    };
    let viewport = Device::Ios.viewport(orientation);
    let work = viewport.content();
    let size = format!("iOS: {} × {} px", viewport.size.width, viewport.size.height);
    let area = format!("Content area: {} × {} px", work.width, work.height);

    view! {
        <Column gap={8.0}>
            <Text text={size} bold={true}/>
            <Text text={area}/>
            <Button key={rotate} action={rotate} label="Change orientation"/>
        </Column>
    }
}
```

## שימוש

```rust
use ffcrate::{Node, component, hooks::Scope, view};
use ffcrate_preview::{Device, Orientation};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let landscape = use_state(|| false);
    let rotate = on_press(|e| landscape.update(e, |value| !value));
    let orientation = if *landscape.get() {
        Orientation::Landscape
    } else {
        Orientation::Portrait
    };
    let viewport = Device::Ios.viewport(orientation);
    let work = viewport.content();
    let size = format!("iOS: {} × {} px", viewport.size.width, viewport.size.height);
    let area = format!("Content area: {} × {} px", work.width, work.height);

    view! { <Button key={rotate} action={rotate} label={area}/> }
}
```

## Rust API

### פרופיל

- [`Device`](/api/rust/ffcrate_preview/enum.Device.html) Platform פרופילים ו-Canvas Free Area.
- [`Orientation`](/api/rust/ffcrate_preview/enum.Orientation.html) - דיוקן ומיקום נוף.
- [`Viewport::content`](/api/rust/ffcrate_preview/struct.Viewport.html#method.content) חישוב את סביבת העבודה שלוקחת בחשבון את האזור הבטוח.

### מארח ואירועים

- [`Preview::paint`](/api/rust/ffcrate_preview/struct.Preview.html#method.paint) Drawing and Application of Effects after Install.
- [`Preview::dispatch`](/api/rust/ffcrate_preview/struct.Preview.html#method.dispatch) העברה של אירועים של משתמשים ופלטפורמה.
- [`Preview::configure`](/api/rust/ffcrate_preview/struct.Preview.html#method.configure) עדכון הפרופיל, הנושא וההעדפות התנועה.

## הגבלות

- Canvas לצייר עץ FFCrate בגיאומטריה של הפרופיל הנבחר.דיאלוגים של המערכת, התנהגות חיישני החומרה ודיוק האותיות של המערכת נבדקים במערכת היעד.
