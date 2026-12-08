# FFCrate

הסבו נתיב עם הטפסים שלו ושמרו על משך החיים של השירותים שמספק המזריק.

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `@Component, @if, @for, ng-content` | Rust - טיפוסים, ילדים Node |
| `signal, computed, effect` | `use_state, use_memo, use_effect` |
| `@Injectable, inject, providers` | `Services, use_service, provide_services` |
| `HttpClient, switchMap, AsyncPipe` | נמל HTTP, בקשה מזהה, תמונות חיצוניות |
| `FormControl, FormGroup, ControlValueAccessor` | שדה, Rust מודל, ActionKind: |
| `RouterOutlet, CanActivate, Resolve` | כתובת: LayoutMatch, Check at theגבול |
| `Overlay, MatDialog, MAT_DIALOG_DATA` | `Dialog, Portal, Context` |

## הסבת התכונה

להעביר מסך אחד לאותה נתוני קלט.

### Components, תבנית ותכנים מתוכננים

Pass a title and an urgent flag. Both rows show the title and add Urgent only when the flag is true.

```typescript
import { Component, input } from "@angular/core";

@Component({
  selector: "order-row",
  template: `
    <div style="display: flex; align-items: center; gap: 8px">
      <span>{{ title() }}</span>
      @if (urgent()) { <span>Urgent</span> }
    </div>`,
})
export class OrderRow {
  readonly title = input.required<string>();
  readonly urgent = input.required<boolean>();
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

### אותות ומחשוב

Angular עוקב אחר קריאת האות.עבור FFCrate cache, מציין את התלות במפורש; מסונכרן עם המשאב שבאפקט לאחר ביצוע.

`use_memo.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn search(cx: &mut Scope<'_>) -> Node {
    let query = use_state(String::new);
    let change = on(ActionKind::Change, |event| {
        query.set(event, event.action.value.clone());
    });
    let input = query.get().clone();
    let matches = use_memo(input.clone(), || {
        let needle = input.trim().to_lowercase();
        ["Atlas", "Notebook", "Wayfinder"]
            .into_iter()
            .filter(|item| item.to_lowercase().contains(&needle))
            .collect::<Vec<_>>()
    });
    view! {
        <View class="gap-2">
            <Field action={change} label="Search projects" value={input} />
            <Text text={matches.join(", ")} />
        </View>
    }
}
```

**בדיקת השינויים**

להחליף קלט אחד ולבדוק רק את הספירה שאתה צריך.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

### שירותים, זריקה ואזורים

התאמת אסימוני ההזרקה לסוג Rust או רעד. הפוך את האפליקציות פעם אחת, להגדיר מחדש את אלה הבדיקה באזור הסצנה.

`services.rs`

```rust
use ffcrate::{Node, hooks::Scope, view};
use std::rc::Rc;

struct WorkspaceName(&'static str);

fn workspace(cx: &mut Scope<'_>) -> Node {
    let label = cx
        .use_service::<WorkspaceName>()
        .map_or("Personal", |name| name.0);
    view! { <Text text={label} /> }
}

fn project(cx: &mut Scope<'_>) -> Node {
    cx.provide_services(
        |services| services.insert(Rc::new(WorkspaceName("Design"))),
        |cx| cx.child("workspace", workspace),
    )
}
```

**בדיקת השינויים**

פותחים שני תחומים עם מקורות הזמנה שונים ומשווים את התוצאות.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

### HTTP ותשובות

התלות של העברת הבקשה האחרונה בנפרד מביטול התחבורה.מודל מקבל רק את מזהה ההתאמה.מנויים וניתוק נשארים באחריותו של המתאם.

`query_result.rs`

```rust
#[derive(Default)]
struct Query<T> {
    active: u64,
    result: Option<Result<T, String>>,
}

impl<T> Query<T> {
    fn start(&mut self) -> u64 {
        self.active += 1;
        self.active
    }

    fn finish(&mut self, ticket: u64, result: Result<T, String>) -> bool {
        if self.active != ticket {
            return false;
        }
        self.result = Some(result);
        true
    }
}
```

**בדיקת השינויים**

התשובה לשאילתה הישנה צריכה להימשך ולהשאיר תוצאה חדשה.

### צורות אקטיביות ואימות

שמור על שגיאות מלוכלכים, נגעים ושר במודל אם הם משנים את ההתנהגות של הטופס. Disa להרכיב את הערך המספרי בעת בדיקה, שמירה על הטקסט הקל.

`validation.rs`

```rust
use ffcrate::{ActionKind::*, Node, Semantic, component, hooks::Scope, view};

#[component]
fn amount(cx: &mut Scope<'_>) -> Node {
    let draft = use_state(String::new);
    let saved = use_state(|| 0u32);
    let value = draft.get().trim().parse::<u32>().ok().filter(|n| *n > 0);
    let edit = on(Change, |e| draft.set(e, e.action.value.clone()));
    let submit = on([Press, Submit], |e| {
        if let Some(value) = value {
            saved.set(e, value);
        }
    });
    let error = if value.is_some() {
        ""
    } else {
        "Enter a positive integer"
    };
    view! {
        <Form action={submit}>
            <Field action={edit} label="Quantity" value={draft.get()} error={error}/>
            <Button action={submit} label="Save" enabled={value.is_some()} semantic={Semantic::Submit}/>
            <Text text={format!("Saved {}", saved.get())}/>
        </Form>
    }
}
```

**בדיקת השינויים**

קלט שגיאה  לא צריך להיות נשלח, איפוס מחדש טיוטה שגיאות.

### סיקור: מאבטחים, נחישות

קישור לפריסה הכללית של סניף נתיב הקבצים, לשמור על הגנת נתונים בשרת ולהגדיר בנפרד את התצוגה של דפים ציבוריים ופרטיים.

`route_params.rs`

```rust
use ffcrate::{Node, View, file_routes, routing, view};

// index.rs exports PAGE = "orders"; orders/[id].rs exports PAGE = "order".
file_routes!("examples/migration_routes", ROUTES, &'static str);

fn screen(view: &View) -> Node {
    let title = match routing::recognize(ROUTES, &view.route) {
        Some(route) => match route
            .param("id")
            .and_then(|id| id.parse::<u64>().ok())
            .filter(|id| *id > 0)
        {
            Some(id) => format!("Order {id}"),
            None if route.route.page == "orders" => "Orders".to_owned(),
            None => "Order not found".to_owned(),
        },
        None => "Page not found".to_owned(),
    };
    view! { <Heading level={1} text={title} /> }
}
```

**בדיקת השינויים**

השווה בקשה ישירה ללא ישיבה, חזרה לאחר כניסה ו- 404.

### CDK Overlay ו- Focus

להחליף את התצורה של השכבה עם הנתונים ואת המיקוד של הסצנה. להעביר את התלויות של דיאלוג מסוים באמצעות אביזרים או ההקשר.

`layers.rs`

```rust
use ffcrate::{ActionKind, Align, ColorRole, GlobalId, Layer, Node, Placement, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let draft = use_state(String::new);
    let floating = use_state(|| false);
    let move_it = on_press(|e| floating.update(e, |value| !value));
    let edit = on(ActionKind::Change, |e| {
        draft.set(e, e.action.value.clone())
    });
    let layer = (*floating.get()).then(|| Layer::anchored(move_it, Placement::Below));

    view! {
        <Column gap={9.0} align={Align::Start}>
            <Button key={move_it} action={move_it} label="Move draft"/>
            <Portal id={GlobalId::new(16)} layer={layer}>
                <Input key={edit} action={edit} width={212.0} text={draft.get().as_str()}
                       placeholder="Write a note" background_role={ColorRole::Field}
                       border_role={ColorRole::Border} radius={6.0}/>
            </Portal>
        </Column>
    }
}
```

**בדיקת השינויים**

Close Escape ו-Re focus to the Open כפתור.

[תיעוד הדוגמה](/he/libraries/layers/)

101,717 כוכבי GitHub ב 2026-12-04. [מקור אינדיקטור](https://github.com/angular/angular)

## השוואה ל־FFCrate

### ניהול תלות

#### `Angular`

Angular משתמשת בזרקות היררכיות וספקים עבור תלות יישומים ועצים רכיב.

[תיעוד הפרויקט](https://angular.dev/guide/di/hierarchical-dependency-injection)

#### FFCrate

שירותים יוצרים אזורים מטיפוס עם Override.ממשק אחד ניתן להחליף עם יישום מבחן ושימוש על מארחים שונים.

[תיעוד FFCrate](/he/guides/architecture/)

### מארקים והתפתחויות

#### `Angular`

תבניות Angular מקשרות קלטות, פלטות וסימנים ל-DOM.

[תיעוד הפרויקט](https://angular.dev/guide/templates)

#### FFCrate

הצג! בונה Node מנכסים בעלי ניסיון רב.אירועים עוברים חוזה סצנה אחד שניתן להפעיל ב- Testkit.

[תיעוד FFCrate](/he/libraries/macros/)

## תעדו את ההתנהגות המקורית

מרכיבים של סטנדיליון, תלותים באי הזרקור, משמרי נתיב, תוקף ומפעילי RxJS עבור מסלול אחד.

## הסבת התצוגה

להעביר את התבנית ואת המאזינים המארחים כדי להציג!, הקלד את הטפסים, ואת הווידג'טים כלליים או פונקציות להנחיות. השתמש סצנה או ComponentScene עבור מחזור החיים שלך.

## נתונים ומארח

התחברו לשירותי Rust שלכם באמצעות Services::scope או טיעונים. תארו את הסימנטיקה של ביטול/merge עבור זרמים ומזינים את התמונות לתוך הסצנה.

## השוו בין שתי הגרסאות

בדוק את שני ההיקף הקן, הרס המנוי, אימות ה- Async, אבטחת נתיב וסדר סמנטי מקלדת.

[תיעוד הפרויקט](https://angular.dev/guide/di)

## ספריות וכלים

- [Playwright](/he/migrate/angular/playwright/index.md)
- [Tailwind CSS](/he/migrate/angular/tailwind/index.md)
- [Zod](/he/migrate/angular/zod/index.md)
- [RxJS](/he/migrate/angular/rxjs/index.md)
- [חומר ngular / CDK](/he/migrate/angular/angular-material/index.md)
- [NgRx](/he/migrate/angular/ngrx/index.md)
- [ngx-translate](/he/migrate/angular/ngx-translate/index.md)
- [Angular Laner](/he/migrate/angular/angular-router/index.md)
