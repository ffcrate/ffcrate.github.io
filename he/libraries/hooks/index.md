# הוקים

שמרו מצב של רכיבים, הריצו אפקטים, קראו הקשר והירשמו למאגרים חיצוניים מתוך הסצנה.

macOS: Windows

`ComponentScene` ו־`Scope` מזהים מצב לפי חלון, מפתח רכיב ושם תא. `use_memo` מחשב שוב כשהתלויות משתנות.

אפקטים פועלים אחרי החלת השינויים. ספקו ל־`use_sync_external_store` תמונת מצב ל־SSR ופונקציית מינוי לרכיב המחובר.

## התחלה מהירה

macOS או Windows · מן השורש של המאגר

```sh
cargo run --locked --offline -p ffcrate --example counter
```

בהיסטוריה של הוקס תוכלו גם לבדוק את הקשר, קישורים חיוניים ושמירה חיצונית.

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let items = use_state(|| 120_u32);
    let add = on_press(|e| items.update(e, |n| n.saturating_add(40)));
    let total = *items.get();
    let groups = use_memo(total, || total / 40);
    let status = format!("{total} items · {groups} groups");

    view! {
        <Column gap={10.0}>
            <Text text={status}/>
            <Button key={add} action={add} label="Add 40 items"/>
        </Column>
    }
}
```

## שימוש

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let items = use_state(|| 120_u32);
    let add = on_press(|e| items.update(e, |n| n.saturating_add(40)));
    let total = *items.get();
    let groups = use_memo(total, || total / 40);
    let status = format!("{total} items · {groups} groups");

    view! { <Button key={add} action={add} label={status}/> }
}
```

## מדריך עזר להוקים

התחילו בצורות המקוצרות בתוך `#[component]`. קשרו ערכים ופעולות באמצעות `let name = hook(...)` ברמה העליונה. שם המשתנה משמש כמפתח. כתבו את `use_effect`, `use_imperative_handle` ו־`use_debug_value` כפקודות ברמה העליונה. לכל אפקט וידית אימפרטיבית יש תא משלהם לפי מקום הקריאה. השתמשו במתודות בעלות שם של `cx` בפונקציות עזר, כשנדרש מפתח פריט יציב בלולאה או כשצריך לשמור את המפתח אחרי שינוי שם או לשתף אותו בין קריאות. התקינו את רכיב השורש באמצעות `ComponentScene::new(1, component)`.

### מצב וערכים מחושבים

#### `use_state`

שומר ערך עבור מופע הרכיב, למשל מונה או טיוטה.

ספקו פונקציית אתחול וקראו את הערך באמצעות `get`. בטיפול באירוע, השתמשו ב־`update` כדי לעדכן לפי הערך האחרון שנשמר.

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

שמרו על מפתח התא הקיים כשמשנים שם של משתנה שכבר שומר מצב.

```rust
let filter = cx.use_state("query", String::new);
```

[חתימה ב־Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_state)

#### `use_derived`

מחשב ערך לרינדור הנוכחי, למשל את הסכום בעגלת הקניות.

הסגור מופעל בכל פעם שהרכיב מחושב. השתמשו בו בחישובים טהורים שאינם זקוקים למטמון.

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn total(cx: &mut Scope<'_>) -> Node {
    let quantity = use_state(|| 3_u32);
    let total_cents = use_derived(|| *quantity.get() * 499);
    let total = format!("${}.{:02}", total_cents / 100, total_cents % 100);
    view! { <Text text={total} /> }
}
```

[חתימה ב־Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_derived)

#### `use_memo`

משתמש שוב בתוצאה יקרה לחישוב, למשל רשימה מסוננת, כל עוד הקלט נשאר זהה.

העבירו כל קלט משתנה כתלות. התלויות מושוות באמצעות `PartialEq`. בחיפוש, כללו את השאילתה ואת גרסת הרשומות.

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

תנו לכל חישוב מפתח נפרד כשפונקציית עזר שומרת במטמון תצוגות מקדימות של כמה רשומות באותו טווח.

```rust
let preview = cx.use_memo(&format!("preview-{id}"), revision, build_preview);
```

[חתימה ב־Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_memo)

### אפקטים וניפוי שגיאות

#### `use_effect`

יוצר מינוי למקור חיצוני או שולח פקודת חלון כשהרכיב מותקן.

האתחול מתבצע אחרי החלת העץ ושוב כשהתלויות משתנות. העבירו `()` כדי לקשור אותו להתקנה. החזירו פונקציית ניקוי לביטול המינוי לפני אתחול חוזר ובעת פירוק הרכיב. האתחול לא מתבצע ב־SSR.

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn editor(cx: &mut Scope<'_>) -> Node {
    let field = use_element_ref();
    use_effect((), move |commands| {
        field.focus(commands);
        None
    });
    view! { <Input reference={field} placeholder="Draft" /> }
}
```

העבירו מפתח מפורש לאפקט בפונקציית עזר. תנו לכל קריאה חוזרת מפתח נפרד כדי לשייך לכל אתחול פעולת ניקוי משלו.

```rust
cx.use_effect("focus-draft", (), move |commands| {
    field.focus(commands);
    None
});
```

[חתימה ב־Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_effect)

#### `use_debug_value`

הציגו ערך כמו מצב החיבור במפקח הרכיבים.

העבירו פונקציית סגירה שמעצבת את הערך. היא נקראת בגרסאות ניפוי שגיאות.

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn filter(cx: &mut Scope<'_>) -> Node {
    let active = use_state(|| false);
    let toggle = on_press(|event| {
        active.update(event, |previous| !previous);
    });
    let status = if *active.get() { "Open only" } else { "All" };
    use_debug_value(|| status.to_owned());
    view! { <Button action={toggle} label={status} /> }
}
```

הוסיפו תווית כשצריך להבחין בין כמה ערכי ניפוי שגיאות במפקח.

```rust
cx.use_debug_value("Task filter", || status.to_owned());
```

[חתימה ב־Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_debug_value)

### הפניות לערכים ולאלמנטים

#### `use_ref`

שומר מידע שניתן לשנות ושאינו מוצג בתצוגה, למשל אסימון בקשה.

אותו מופע ואותו תא מחזירים את אותו `Rc<RefCell<T>>`. כתיבה דרך ההפניה אינה מתזמנת רינדור. שחררו את ההשאלה לפני האירוע הבא.

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn submit(cx: &mut Scope<'_>) -> Node {
    let attempts = use_ref(|| 0_u32);
    let action = on_press(|_| {
        let previous = *attempts.borrow();
        *attempts.borrow_mut() = previous.saturating_add(1);
    });
    view! { <Button action={action} label="Submit" /> }
}
```

תנו לכל שורה מפתח מפורש כשפונקציית עזר שומרת הפניה נפרדת לכל שורה.

```rust
let attempts = cx.use_ref(&format!("attempts-{row_id}"), || 0_u32);
```

[חתימה ב־Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_ref)

#### `use_element_ref`

ממקד שדה קלט או בוחר חלק מהטקסט שלו מתוך פקד אחר.

חברו את ההפניה באמצעות מאפיין JSX בשם `reference`. שלחו את הפקודה ממטפל או מאפקט אחרי החלת העץ. הצומת צריך להיות מותקן באותו חלון ולתמוך בפעולה.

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

השתמשו במפתח פריט יציב כשלולאה יוצרת יעד מיקוד לכל שורה באותו טווח.

```rust
let field = cx.use_element_ref(&format!("order-code-{row_id}"));
```

[חתימה ב־Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_element_ref)

#### `use_imperative_ref`

יוצר ברכיב האב הפניה בעלת טיפוס לפקודות שרכיב הילד חושף.

העבירו את ההפניה לרכיב הילד. `current()` מחזירה `None` לפני שהילד מפרסם את הממשק ואחרי פירוקו.

```rust
use ffcrate::{
    Node, component,
    hooks::{ElementRef, ImperativeRef, Scope},
    view,
};

struct EditorCommands {
    input: ElementRef,
}

#[component]
fn editor(cx: &mut Scope<'_>, output: &ImperativeRef<EditorCommands>) -> Node {
    let input = use_element_ref();
    use_imperative_handle(output, input, move || EditorCommands { input });
    view! { <Input reference={input} placeholder="Order" /> }
}

#[component]
fn form(cx: &mut Scope<'_>) -> Node {
    let editor_ref = use_imperative_ref::<EditorCommands>();
    let focus = on_press(|event| {
        if let Some(editor) = editor_ref.current() {
            editor.input.focus(event.commands);
        }
    });
    let field = cx.child("editor", |cx| editor(cx, &editor_ref));
    view! {
        <View class="gap-2">
            {field}
            <Button action={focus} label="Focus editor" />
        </View>
    }
}
```

תנו להפניות שמות כשפונקציית עזר של ההורה יוצרת ידיות לכמה מופעי ילד באותו טווח.

```rust
let editor_ref = cx.use_imperative_ref::<EditorCommands>(&format!("editor-{row_id}"));
```

[חתימה ב־Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_imperative_ref)

#### `use_imperative_handle`

חושף פעולות מסוימות של רכיב הילד, למשל מיקוד העורך שלו.

רכיב הילד יוצר את הממשק אחרי החלת העץ. שינוי בתלות מחליף את הממשק הקודם. פירוק הרכיב מנקה אותו.

```rust
use ffcrate::{
    Node, component,
    hooks::{ElementRef, ImperativeRef, Scope},
    view,
};

struct EditorCommands {
    input: ElementRef,
}

#[component]
fn editor(cx: &mut Scope<'_>, output: &ImperativeRef<EditorCommands>) -> Node {
    let input = use_element_ref();
    use_imperative_handle(output, input, move || EditorCommands { input });
    view! { <Input reference={input} placeholder="Order" /> }
}

#[component]
fn form(cx: &mut Scope<'_>) -> Node {
    let editor_ref = use_imperative_ref::<EditorCommands>();
    let focus = on_press(|event| {
        if let Some(editor) = editor_ref.current() {
            editor.input.focus(event.commands);
        }
    });
    let field = cx.child("editor", |cx| editor(cx, &editor_ref));
    view! {
        <View class="gap-2">
            {field}
            <Button action={focus} label="Focus editor" />
        </View>
    }
}
```

תנו לפרסום מפתח מפורש כשיוצרים את הידית בפונקציית עזר בלי `#[component]`.

```rust
cx.use_imperative_handle("editor-commands", output, input, move || EditorCommands { input });
```

[חתימה ב־Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_imperative_handle)

### אירועים

#### `on_press`

טפלו בהפעלה של כפתור או של פקד אחר שאפשר ללחוץ עליו.

העבירו את המזהה שהתקבל בתור `action` של הפקד. בעת ניתוב האירוע, פונקציית הטיפול מקבלת `HookEvent` עם הפעולה, המודל ופקודות המארח.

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

שמרו על מפתח הפעולה אם קריאה אחרת כבר משתמשת בו כדי להגיע לפונקציית הטיפול הזאת.

```rust
let add = cx.on_press("increment", |event| count.update(event, |n| n.saturating_add(1)));
```

[חתימה ב־Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.on_press)

#### `on`

טפלו בסוג מסוים של אירוע, כגון שינוי בשדה קלט.

העבירו את המזהה שהתקבל בתור `action` של הפקד. פונקציית הטיפול פועלת כשגם המזהה וגם `ActionKind` תואמים.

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

השתמשו באותו מפתח מפורש כשפקד אחד שולח סוגי אירועים שונים לפונקציות טיפול שונות.

```rust
let edit = cx.on("search", ActionKind::Change, update_query);
cx.on("search", ActionKind::Submit, submit_query);
```

[חתימה ב־Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.on)

### הקשר, שירותים ומאגרים

#### `use_context`

קורא ערך משותף בתת־עץ, למשל הגדרות המסך.

`Context<T>` מגדיר שם, טיפוס וערך ברירת מחדל. הספק הקרוב ביותר מספק את הערך לצאצאיו.

```rust
use ffcrate::{
    Node, component,
    hooks::{Context, Scope},
    view,
};

static WORKSPACE: Context<&'static str> = Context::new("example.workspace", || "Unassigned");

#[component]
fn badge(cx: &mut Scope<'_>) -> Node {
    let workspace = use_context(&WORKSPACE);
    view! { <Text text={*workspace} /> }
}

#[component]
fn page(cx: &mut Scope<'_>) -> Node {
    let personal = use_state(|| false);
    let switch = on_press(|event| personal.update(event, |value| !value));
    let workspace = if *personal.get() { "Personal" } else { "Team" };
    let badge = cx.provide_context(&WORKSPACE, workspace, |cx| cx.child("badge", badge));
    view! {
        <View class="gap-2">
            {badge}
            <Button action={switch} label="Switch workspace" />
        </View>
    }
}
```

[חתימה ב־Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_context)

#### `provide_context`

מגדיר ערך הקשר למסך או לתת־עץ קטן יותר.

בנו את הצאצאים בתוך הסגור של הספק. עקבו אחר אותו מבנה בעת שיגור אירועים, כדי שהמטפלים יקראו את אותו הקשר.

```rust
use ffcrate::{
    Node, component,
    hooks::{Context, Scope},
    view,
};

static WORKSPACE: Context<&'static str> = Context::new("example.workspace", || "Unassigned");

#[component]
fn badge(cx: &mut Scope<'_>) -> Node {
    let workspace = use_context(&WORKSPACE);
    view! { <Text text={*workspace} /> }
}

#[component]
fn page(cx: &mut Scope<'_>) -> Node {
    let personal = use_state(|| false);
    let switch = on_press(|event| personal.update(event, |value| !value));
    let workspace = if *personal.get() { "Personal" } else { "Team" };
    let badge = cx.provide_context(&WORKSPACE, workspace, |cx| cx.child("badge", badge));
    view! {
        <View class="gap-2">
            {badge}
            <Button action={switch} label="Switch workspace" />
        </View>
    }
}
```

[חתימה ב־Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.provide_context)

#### `use_service`

מקבל תלות לפי טיפוס, למשל את מקור הנתונים של מסך.

הדריסה הקרובה ביותר גוברת על ההגדרה הכללית של היישום. טפלו ב־`MissingService` בגבול המסך כדי שהמשתמש יוכל לראות מה השתבש.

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

[חתימה ב־Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_service)

#### `provide_services`

מספק מימוש מקומי, למשל מקור נתונים מדומה למסך בבדיקה.

רשמו את המימוש החלופי באמצעות `Services::insert` ובנו את הצאצאים בתחום השירות. יתר הקישורים נפתרים בתחום האב.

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

[חתימה ב־Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.provide_services)

#### `use_sync_external_store`

מסנכרן רכיב עם מאגר שיכול להשתנות מחוץ לסצנה.

העבירו את זהות המאגר, מינוי שניתן לבטל ופונקציות לקריאת תמונות מצב מהלקוח ומהשרת. קראו ל־`StoreSignal::notify` אחרי כתיבה. הרינדור הראשון בזמן החיבור בצד הלקוח משתמש בתמונת המצב מהשרת.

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

תנו מפתח תא לכל מינוי שנוצר בפונקציית עזר. העבירו מזהה נפרד למאגר כדי להחליף את המינוי כשמקורו משתנה.

```rust
let revision = cx.use_sync_external_store(
    "orders-feed", store_id, subscribe, snapshot, server_snapshot,
);
```

[חתימה ב־Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_sync_external_store)

### מידות חלון

#### `use_safe_area`

קורא את שולי האזור הבטוח שנותרו סביב התוכן, למשל סביב מגרעת במסך הטלפון. הפעילו את התכונה `safe-area`.

לפני המדידה הראשונה הערך עשוי להיות `None`. החילו את השוליים שנותרו פעם אחת. המארח מודד בנפרד את הכיסוי של המקלדת.

```rust
#[cfg(feature = "safe-area")]
fn inset_panel(cx: &mut ffcrate::hooks::Scope<'_>) -> ffcrate::Node {
    let insets = cx
        .use_safe_area()
        .unwrap_or(ffcrate::SafeArea::ZERO)
        .insets();
    let padding = ffcrate::Edges {
        top: insets.top() + 12.0,
        bottom: insets.bottom() + 12.0,
        left: insets.left() + 12.0,
        right: insets.right() + 12.0,
    };
    ffcrate::view! {
        <View class="bg-canvas" padding_edges={padding}>
            <Heading level={1} text="Orders" />
        </View>
    }
}
```

[חתימה ב־Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_safe_area)

#### `use_dimensions`

בוחר פריסה לפי גודל החלון שנמדד, למשל פריסה קומפקטית כשהרוחב קטן מ־700 פיקסלים.

השתמשו ב־`content()` לאזור הזמין לסצנה וב־`window()` לחלון כולו. התכונה `viewport` כוללת את ממשקי המידות והכיוון.

```rust
#[cfg(all(feature = "dimensions", feature = "orientation"))]
fn window_size(cx: &mut ffcrate::hooks::Scope<'_>) -> ffcrate::Node {
    let width = cx
        .use_dimensions()
        .map_or(0.0, |size| size.content().width());
    let status = if width >= 700.0 { "Wide" } else { "Compact" };
    ffcrate::view! { <Text text={status} /> }
}
```

[חתימה ב־Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_dimensions)

#### `use_orientation`

קורא את כיוון הממשק ואת הכיוון הפיזי של המכשיר.

נעילת סיבוב יכולה להשאיר את `screen` במצב אנכי כש־`device` במצב אופקי. טפלו ב־`None` לפני המדידה הראשונה.

```rust
#[cfg(all(feature = "dimensions", feature = "orientation"))]
fn orientation_status(cx: &mut ffcrate::hooks::Scope<'_>) -> ffcrate::Node {
    let status = cx.use_orientation().map_or_else(
        || "Orientation unavailable".into(),
        |value| format!("Screen {:?}", value.screen),
    );
    ffcrate::view! { <Text text={status} /> }
}
```

[חתימה ב־Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_orientation)

#### `use_viewport`

קורא מידות חלון, כיוון ושוליים בטוחים מאותה מדידה של המארח.

השתמשו בתמונת המצב כשהפריסה בסיבוב תלויה בכמה ערכים. `snapshot.safe_area()` קוראת את השוליים מאותה גרסה.

```rust
#[cfg(all(feature = "dimensions", feature = "orientation"))]
fn geometry_status(cx: &mut ffcrate::hooks::Scope<'_>) -> ffcrate::Node {
    let status = match cx.use_viewport() {
        Some(snapshot) => format!(
            "{} px · {:?} · revision {}",
            snapshot.dimensions.content().width(),
            snapshot.orientation.screen,
            snapshot.revision
        ),
        None => "Waiting for window measurement".to_owned(),
    };
    ffcrate::view! { <Text text={status} /> }
}
```

[חתימה ב־Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_viewport)

### משימות רקע

#### `use_worklet`

מקשר רכיב לתוכנית רקע בעלת שם שנרשמה במארח.

ההוק מחזיר ידית לתוכנית. בפונקציית טיפול באירוע, קראו ל־`spawn` כדי ליצור תהליכון ול־`run` כדי לשלוח משימה. לפני הרצת הדוגמה, [Register the background program](/he/libraries/worklets/).

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

// Register the worker implementation under this ID in the host.
const PROGRAM: u64 = 39_202;

#[component]
fn calculate(cx: &mut Scope<'_>) -> Node {
    let status = use_state(|| "Idle".to_owned());
    let worker = use_worklet(PROGRAM);
    let run = on_press(|event| {
        status.set(event, "Running".to_owned());
        worker.spawn(event);
        worker.run(event, "48");
    });
    let cancel = on_press(|event| worker.cancel(event));
    cx.on_worklet(&worker, |event| match event.action.kind {
        ActionKind::WorkletProgress
        | ActionKind::WorkletSucceeded
        | ActionKind::WorkletFailed => status.set(event, event.action.value.clone()),
        ActionKind::WorkletCancelled => status.set(event, "Cancelled".to_owned()),
        _ => {}
    });
    view! {
        <View class="gap-2">
            <Text text={status.get()} />
            <Row class="gap-2">
                <Button action={run} label="Calculate" />
                <Button action={cancel} label="Cancel" />
            </Row>
        </View>
    }
}
```

תנו לתהליכון שם ברור כדי לזהות אותו בכלי האבחון או כדי לשמור על המזהה שלו כששם המשתנה המקומי משתנה.

```rust
let worker = cx.use_worklet("Order export", PROGRAM);
```

[חתימה ב־Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.use_worklet)

#### `on_worklet`

מעדכן את התצוגה כשהעובד מדווח על התקדמות, סיום או שגיאה.

קראו את המצב מ־`event.action.kind` ואת נתוני ההודעה מ־`event.action.value`. טפלו בביטול ובכישלון. אם משימות יכולות לחפוף, הוסיפו מזהה משימה להודעות שלהן.

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

// Register the worker implementation under this ID in the host.
const PROGRAM: u64 = 39_202;

#[component]
fn calculate(cx: &mut Scope<'_>) -> Node {
    let status = use_state(|| "Idle".to_owned());
    let worker = use_worklet(PROGRAM);
    let run = on_press(|event| {
        status.set(event, "Running".to_owned());
        worker.spawn(event);
        worker.run(event, "48");
    });
    let cancel = on_press(|event| worker.cancel(event));
    cx.on_worklet(&worker, |event| match event.action.kind {
        ActionKind::WorkletProgress
        | ActionKind::WorkletSucceeded
        | ActionKind::WorkletFailed => status.set(event, event.action.value.clone()),
        ActionKind::WorkletCancelled => status.set(event, "Cancelled".to_owned()),
        _ => {}
    });
    view! {
        <View class="gap-2">
            <Text text={status.get()} />
            <Row class="gap-2">
                <Button action={run} label="Calculate" />
                <Button action={cancel} label="Cancel" />
            </Row>
        </View>
    }
}
```

[חתימה ב־Rustdoc](/api/rust/ffcrate/hooks/struct.Scope.html#method.on_worklet)

## הגבלות

- השפעות דורשות אחסון שגורם לקחת מעמד.כאשר להציג את השרת HTML השפעות לוואי אינן מופעלות.
