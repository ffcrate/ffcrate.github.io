# ניווט וקישורים עמוקים

התאימו נתיבים לפי קבצים, שמרו מצב בחזרה למסך הקודם ופתחו את האפליקציה מקישור עומק.

macOS: Windows

`NavigationStack` שומר טיוטה, מיקוד וגלילה בנפרד לכל רשומה. חזרה פותחת את הרשומה הקודמת עם המצב שלה.

במחשב רשמו סכמת URL כדי שהמערכת תפתח קישור עומק באפליקציה. בדפדפן הנתב מתאים את הנתיב והפרמטרים ומטפל בהיסטוריה.

## התחלה מהירה

macOS או Windows · מן השורש של המאגר

```sh
cargo run --locked --offline -p ffcrate-gallery
```

במגוון הקבצים, הקלד את התרשים, סורק את המגזינים והחלף בין סיכום ופרטים.

## JSX

```rust
use ffcrate::{NavigationStack, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let window = cx.window();
    let open = on_press(|e| {
        NavigationStack::load(e.model, window, "orders", "/orders/").push(e.model, "/orders/42/");
    });
    let back = on_press(|e| {
        NavigationStack::load(e.model, window, "orders", "/orders/").pop(e.model);
    });
    let stack = NavigationStack::load(cx.model(), window, "orders", "/orders/");
    let detail = stack.can_pop();
    let page = stack.current();
    let (action, caption) = if detail {
        (back, "Back to")
    } else {
        (open, "Open Project Atlas")
    };

    stack.render(|screen| {
        let input = if detail {
            view! { <Spacer/> }
        } else {
            view! { <Input key={screen.key(1)} placeholder="List draft"/> }
        };
        view! {
            <Column gap={8.0}>
                <Text text={page.route()}/>{input}
                <Button key={action} action={action} label={caption}/>
            </Column>
        }
    })
}
```

## שימוש

```rust
use ffcrate::{NavigationStack, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let window = cx.window();
    let open = on_press(|e| {
        NavigationStack::load(e.model, window, "orders", "/orders/").push(e.model, "/orders/42/");
    });
    let back = on_press(|e| {
        NavigationStack::load(e.model, window, "orders", "/orders/").pop(e.model);
    });
    let stack = NavigationStack::load(cx.model(), window, "orders", "/orders/");
    let detail = stack.can_pop();
    let page = stack.current();
    let (action, caption) = if detail {
        (back, "Back to")
    } else {
        (open, "Open Project Atlas")
    };

    stack.render(|_| {
        view! {
            <Column gap={8.0}>
                <Text text={page.route()}/>
                <Button key={action} action={action} label={caption}/>
            </Column>
        }
    })
}
```

## Rust API

### מסלולי קובץ

- [`file_routes!`](/api/rust/ffcrate/macro.file_routes.html) - מסלולי טפסים בשלב ההרכבה.
- [`recognize`](/api/rust/ffcrate/routing/fn.recognize.html) מצא את המסלול ואת הפרמטרים הדינמיים שלו.
- [`Match::render_layouts`](/api/rust/ffcrate/routing/struct.Match.html#method.render_layouts) - הכנס את הדף ב-Koned Slot.
- [`Match::dispatch_layouts`](/api/rust/ffcrate/routing/struct.Match.html#method.dispatch_layouts) - מעביר את הפעולה למטפלים של הקליפה הפעילה.

### הפסקות והעברות

- [`NavigationStack`](/api/rust/ffcrate/struct.NavigationStack.html) מאחסנת רצף של מקרים של מסכים במודל.
- [`NavigationStack::render`](/api/rust/ffcrate/struct.NavigationStack.html#method.render) - מקשר את הביצועים להקלטה הנוכחית של הערימה.
- [`Screen::key`](/api/rust/ffcrate/struct.Screen.html#method.key) מסיר את מפתח הצומת מהזהות של מסך מסוים.
- [`DeepLinks`](/api/rust/ffcrate/struct.DeepLinks.html) - ניתוח הקישור והאימות של הרישום של היישום.

## הגבלות

- כדי לחזור מהדפדפן לאפליקציה המקומית, להירשם את התוכנית שלך URL בחבילת OS.
