# Ionic / Capacitor FFCrate

הסבו דף Ionic אחד ומפו קריאות תוספי Capacitor לשירותי המכשיר הנתמכים.

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `ion-button, ion-input, Shadow DOM` | `Button, Field, Actions` |
| `IonRouterOutlet, ion-tabs, IonBackButton` | ניווט, קובץ_ Pathways!, מודל לשוניות |
| `Capacitor plugins, registerPlugin` | בקשה / Reply, Fiter פלטפורמה |
| `Capacitor webDir, service worker` | FFCrate Web, יצוא ו Offline מזומנים |

## הסבת התכונה

להעביר מסך אחד לאותה נתוני קלט.

### אירועים ומפגשים

Keep the same supplied draft, valid flag and action handlers. Both views display a labeled field and enable Save only for a valid draft.

```html
<ion-input label="Quantity" labelPlacement="stacked" [value]="draft"
           (ionInput)="onAmountInput($event)"></ion-input>
<ion-button [disabled]="!valid" (click)="save()">Save</ion-button>
```

`quantity_fields.rs`

```rust
use ffcrate::{Node, view};

fn quantity(draft: &str, valid: bool, edit: u64, save: u64) -> Node {
    view! {
        <View>
            <Field action={edit} label="Quantity" value={draft}/>
            <Button action={save} label="Save" enabled={valid}/>
        </View>
    }
}
```

**בדיקת השינויים**

Type into Quantity and toggle valid from the parent. Verify field updates and whether Save can be pressed.

### IonRouterOutlet, tabs & Back

הסירו את הכללים להצלת ערימה של כל הכרטיסיה וחומרה בחזרה.כתובות חיצוניות מתאספות ללא קשר לכרטיסיה.

`routing.rs`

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

**בדיקת השינויים**

חזור אל הכרטיסיה שנפתחה בעבר ובדוק כי הטיוטה וההיסטוריה נשמרים.

[תיעוד הדוגמה](/he/libraries/routing/)

### Capacitor ו- Native Operations

השווה את שיטות התוסף למארחי המטרה ואת הרשאות, שמור את הגשר כבקשה למארח אם הפעולה אינה בגרעין.

`system_capability.rs`

```rust
use ffcrate::system::{Operation, Reply, Request, Status};

fn capabilities(action_id: u64) -> Request {
    Request::capabilities(action_id)
}

fn result(encoded: &str, operation: Operation) -> Result<bool, String> {
    let reply = Reply::decode(encoded).ok_or("Invalid host reply")?;
    if reply.status != Status::Ready {
        return Err(reply
            .message()
            .unwrap_or("Operation unavailable")
            .to_owned());
    }
    Ok(reply.supports(operation))
}
```

**בדיקת השינויים**

בדוק את ההשקה בדפדפן ללא תוסף Native ועל המכשיר עם זה.

### PWA, נכסי אינטרנט ולא מקוון

בנפרד SSR, משאבים לא מקוון, ותצורת הקליפה Native.מבחן לא מקוון צריך להתחיל עם התקנת הגרסה הנכונה של משאבים.

`web.rs`

```rust
use ffcrate::{ActionKind, ColorRole, Node, component, hooks::Scope, view, web::Dom};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let title = use_state(|| String::from("Design & review"));
    let change = on(ActionKind::Change, |e| {
        title.set(e, e.action.value.clone())
    });

    let page = view! { <Heading level={2} text={title.get().as_str()}/> };
    let html = Dom::new(&page).html();
    view! {
        <Column gap={10.0}>
            <Field key={change} action={change} label="Heading" value={title.get().as_str()}/>
            {page}
            <Text wrap={true} text={html} color_role={ColorRole::Secondary}/>
        </Column>
    }
}
```

**בדיקת השינויים**

להפעיל את דף הבית, לפתוח מחדש במצב לא מקוון, ולבדוק אישור בעת החזרת הרשת.

[תיעוד הדוגמה](/he/libraries/web/)

52,788 GitHub: Ionic Framework Stars at 2026-12-04. [מקור אינדיקטור](https://github.com/ionic-team/ionic-framework)

## השוואה ל־FFCrate

### Interface On Mobile Hosts

#### `Ionic / Capacitor`

Ionic משתמשת רכיבי אינטרנט ו- CSS בדפדפן או ביישום היברידי.

[תיעוד הפרויקט](https://ionicframework.com/docs)

#### FFCrate

FFCrate נותן לדפדפן עץ DOM סמנטי, ו Native מארח סצנה משותפת Rust עבור Canvas, קלט מקומי וחלונות.

[תיעוד FFCrate](/he/libraries/core/)

### מערכת Plug-ins

#### `Ionic / Capacitor`

Capacitor נותן גישה קוד אינטרנט למערכת APIs באמצעות תוספים מארחים.

[תיעוד הפרויקט](https://capacitorjs.com/docs)

#### FFCrate

FFCrate מספק סוגים של Rust עבור החלטות, מדיה ואירועים מחזור חיים. לבנות מערכות לבדוק את הערכים הדרושים עבור כל מערכת ההפעלה.

[תיעוד FFCrate](/he/api/#ffcrate-system)

## תעדו את ההתנהגות המקורית

תוסף Unplug, routing /outlet, שטח בטוח, schema URLs, ושימוש ב- CSS Shadow DOM. Note אשר תכונות תלויות ב- WebView.

## הסבת התצוגה

שים אלמנטים איטוניים בתצוגה, שדות, פורטלים וערימות. השאירו HTML חיצוני ב- WebView במידת הצורך.כאשר השוואתי, לגלול שיא של אזורים מזוננות ובריחה/back.

## נתונים ומארח

תרגם שאילתות לפלטפורמה מ JS מבטיח מודול FFCrate או מתאם, לבדוק את הזכויות ואת סוגי התוצאות.

## השוו בין שתי הגרסאות

על iOS / Android, לבדוק את המקלדת, לחזור מהמצלמה, קישור / עקבי ו הרשאות. באינטרנט, SSR וחשיפה של הצורה לאחר ניקוי הטמון.

[תיעוד הפרויקט](https://ionicframework.com/docs)

## ספריות וכלים

- [Tailwind CSS](/he/migrate/ionic/tailwind/index.md)
- [תגובה נתב](/he/migrate/ionic/react-router/index.md)
- [Capacitor](/he/migrate/ionic/capacitor/index.md)
- [@ionic/storage](/he/migrate/ionic/ionic-storage/index.md)
- [Expo FileSystem](/he/migrate/ionic/expo-file-system/index.md)
- [Angular Laner](/he/migrate/ionic/angular-router/index.md)
- [מצלמה אקספו](/he/migrate/ionic/expo-camera/index.md)
