# FFCrate

הסבו מסך JSX אחד ובדקו את המצב והניווט שלו באותן בדיקות.

## Migration examples

- [Build a searchable product list](/he/migrate/react/product-filter/index.md)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `JSX, props, children` | `view!, Node` |
| `className, CSS, flex, grid` | `View, classes!, ColorRole` |
| `useState, setState` | `Scope::use_state, State::update` |
| `useReducer, dispatch` | `Scene::update` |
| `useMemo, selectors` | `use_derived, use_memo` |
| `useEffect, useLayoutEffect` | `Scope::use_effect, WindowCommand` |
| `useRef, forwardRef, useImperativeHandle` | `use_ref, ElementRef, ImperativeRef` |
| `createContext, useSyncExternalStore` | `Context<T>, StoreSignal` |
| `map, key` | `Node::children, Scope::child, GlobalId` |
| `value, onChange, onSubmit` | `Field, ActionKind::Change` |
| `React Router, Outlet, navigate` | `file_routes!, recognize, NavigationStack` |
| `Suspense, lazy, Error Boundary` | `Suspense in view!, Resource, Result` |
| `createPortal, Dialog` | `Portal, Layer, Dialog, GlobalId` |

## הסבת התכונה

להעביר מסך אחד לאותה נתוני קלט.

### מאפייני רכיב וילדיו

Pass a title and an urgent flag. Both rows show the title and add Urgent only when the flag is true.

```tsx
export function OrderRow({ title, urgent }: { title: string; urgent: boolean }) {
  return (
    <div style={{ display: "flex", alignItems: "center", gap: 8 }}>
      <span>{title}</span>
      {urgent && <span>Urgent</span>}
    </div>
  );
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

### מ־CSS לתצוגות ומחלקות עיצוב

הגדירו flex או grid בתצוגה. העבירו עיצוב מותנה למאפיינים או למחלקות שירות. הגדירו במפורש את התנהגות הבוררים שעליה המסך מסתמך.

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

הצרו את החלון. בדקו את גלישת הטקסט ואת מראה הפקדים כשהם ממוקדים או מושבתים.

[תיעוד הדוגמה](/he/libraries/layout/)

### עדכון מצב

Start at zero and render the count in the button. Update from the latest count on each press.

```tsx
import { useState } from "react";

export function Counter() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount(n => n + 1)}>Count {count}</button>;
}
```

`click_count.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn counter(cx: &mut Scope<'_>) -> Node {
    let count = use_state(|| 0u32);
    let add = on_press(|e| count.update(e, |count| count + 1));
    view! { <Button action={add} label={format!("Count {}", count.get())}/> }
}
```

**בדיקת השינויים**

Press twice quickly and verify Count 2.

### פעולות ופונקציות reducer

שייכו אירועים לפעולות בעלות טיפוס. עדכנו מצב ב־`Scene::update` או קראו מתוכה לפונקציית reducer טהורה.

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

הריצו את Add, את Reset ופעולה לא קשורה מאותו מצב התחלתי.

### ערכים נגזרים ומטמון חישובים

חשבו ערכים נגזרים פשוטים בזמן בניית הצומת. שמרו חישובים יקרים במטמון באמצעות `use_memo` וכללו את כל הקלט המשתנה בתלויות.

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

שנו את הרשומות בלי לשנות את השאילתה. הרשימה המסוננת אמורה לשקף את הרשומות החדשות.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

### אפקטים וניקוי

שלחו בקשות שמתחילות בלחיצה מתוך המטפל באירוע. הגדירו מינויים ב־`use_effect` והחזירו פונקציית ניקוי. מדדו את הפריסה באמצעות ממשק המארח.

`use_effect.rs`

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

**בדיקת השינויים**

פתחו את העורך, סגרו אותו ופתחו שוב. המיקוד אמור להיקבע אחרי ההתקנה, בלי להשאיר מינויים כפולים. SSR לא אמור לשלוח פקודת מיקוד.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

### הפניות ופקודות לרכיב ילד

השתמשו ב־`use_ref` לערך משתנה וב־`ElementRef` לשדה מותקן. חשפו את פעולות הילד דרך `ImperativeRef`.

`imperative.rs`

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

**בדיקת השינויים**

קראו לפקודת המיקוד לפני התקנת הילד ואחריה. הסירו אותו ובדקו שההפניה מתנקה.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

### הקשר ומאגרים חיצוניים

השתמשו ב־`Context<T>` לערך משותף לצאצאים. למאגר חיצוני משתנה, ספקו מינוי, פעולת ניקוי ותמונות מצב של הלקוח והשרת.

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

שנו את המאגר מחוץ לרכיב. הרכיב אמור להציג את הערך החדש ולשמור על המצב המקומי.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

### ילדים מותנים ומפתחות רשימה

בנו ב־Rust צמתים אופציונליים ורשימות. השתמשו במזהה הרשומה למפתח השורה ותחום הרכיב שלה. השתמשו ב־`GlobalId` להעברת תוכן מותקן בין הורים באותו חלון.

**בדיקת השינויים**

שנו את סדר השורות. הטיוטה והמיקוד אמורים להישאר עם הרשומה שלהם.

### שדות נשלטים ואימות קלט

שמרו את הטקסט שהוקלד כטיוטה. פענחו ממנו ערך נפרד ואמתו אותו לפני השמירה. השאירו את האימות במטפל השליחה גם כשהלחצן מושבת עבור קלט לא תקין.

```tsx
import { useState } from "react";

export function Amount() {
  const [draft, setDraft] = useState("");
  const [saved, setSaved] = useState(0);
  const amount = Number(draft);
  const valid = /^\+?\d+$/.test(draft.trim()) && amount > 0 && amount <= 4_294_967_295;
  return (
    <form onSubmit={event => {
      event.preventDefault();
      if (valid) setSaved(amount);
    }}>
      <label>Quantity <input value={draft} onChange={event => setDraft(event.target.value)} /></label>
      {!valid && <p>Enter a positive integer</p>}
      <button disabled={!valid}>Save</button>
      <p>Saved {saved}</p>
    </form>
  );
}
```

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

נסו שדה ריק, אפס, אות ואת המספר 18. רק 18 אמור להישמר.

### כתובות URL, פריסות והיסטוריה

שמרו על כתובות URL ציבוריות ופענחו את הפרמטרים בעת התאמת הנתיב. בנו טבלת נתיבים מקבצים. שמרו את הטיוטה של כל ביקור ברשומה שלו במחסנית ובדקו גישה לפני פתיחת המסך.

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

פתחו את `/orders/1042/` ישירות. נסו את `/orders/bad/` ובדקו את המסך של מזהה לא תקין. חזרו ובדקו שהטיוטה הקודמת נשמרה.

### טעינה, שגיאות ו־SSR

Put the loading view in the Suspense fallback and read the resource in its child. Render request errors from the result. Handle lazy code loading separately from data loading.

`suspense.rs`

```rust
use ffcrate::{Node, Resource, component, view};

#[component]
fn order(resource: &Resource<Result<String, String>>) -> Node {
    view! {
        <Suspense fallback={<Text>Loading order...</Text>}>
            {order_result(resource.read()?.as_ref())}
        </Suspense>
    }
}

fn order_result(result: &Result<String, String>) -> Node {
    result.as_ref().map_or_else(
        |error| view! { <Text class="text-danger">{error}</Text> },
        |title| view! { <Heading level={1}>{title}</Heading> },
    )
}
```

**בדיקת השינויים**

נסו תשובה מושהית, הצלחה ושגיאה. קראו את ה־HTML הראשוני מהשרת והשוו לממשק לאחר חיבורו בדפדפן.

### פורטלים וחלונות דו־שיח

הגדירו את השכבה ואת יעד החזרת המיקוד בסגירה. שמרו על אותו `GlobalId` כשהעורך נע בין שורה לחלון דו־שיח באותו חלון.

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

הקלידו בעורך, העבירו אותו לחלון הדו־שיח וסגרו אותו. בדקו את הטיוטה ואת המיקוד.

[תיעוד הדוגמה](/he/libraries/layers/)

252,721 כוכבי GitHub ב 2026-12-04. [מקור אינדיקטור](https://github.com/react/react)

## השוואה ל־FFCrate

### Components ופלטפורמות היעד

#### `React`

תגובה מתארת רכיבים ב- JavaScript ו- TypeScript. React DOM מקשר את העץ לדפדפן.

[תיעוד הפרויקט](https://react.dev/learn)

#### FFCrate

תצוגת Macros! אוספת Node מרכיבי Rust.ניתן לפתוח את הסצנה הכללית בדפדפן או בחלון יליד, ולחסוך סוגים ופעולות של מדינה.

[תיעוד FFCrate](/he/libraries/core/)

### מצב ואפקטים

#### `React`

התגובה מאחסנת את מצב המיזוגים המקומי, והאפקטים קשורים לביצועים ולא חשובים.

[תיעוד הפרויקט](https://react.dev/reference/react/useEffect)

#### FFCrate

ComponentScene תומך במצב ואפקטים.Scene מאפשר לך לבטא באופן מפורש את אותה התנהגות באמצעות עדכון, תצוגה ומודל לבדיקות ⁇ סטיות.

[תיעוד FFCrate](/he/libraries/hooks/)

### HTML ולא מקוון

#### `React`

‏React DOM יכול לרנדר את ה־HTML הראשון בשרת ולחבר אליו את React בדפדפן עם hydrateRoot.

[תיעוד הפרויקט](https://react.dev/reference/react-dom/server)

#### FFCrate

‏FFCrate מייצר HTML מסצנת Rust ומחבר אותו להפעלת Wasm. ייצוא Storybook משתמש ב־Service Worker לפתיחה חוזרת של דפים ציבוריים בלי רשת.

[תיעוד FFCrate](/he/guides/web/)

## תעדו את ההתנהגות המקורית

קח כתובת URL אחת עם הורדות, טופס וגיבוי. Lock HTML לפני hydration, אפשרויות השאילתה, ליצור ערכים על החזרות, ובקשות לא חשובות.

## הסבת התצוגה

להמיר רכיבי JSX לפונקציות המשתמשות בתצוגת האירוע בנפרד והפעלה עם Scene::update ו- Scene::view . השתמש ב- ComponentScene ו- vos עם מפתחות יציבים עבור המדינה המקומית.

## נתונים ומארח

להעביר את ההפחתה ל- Rust יחד עם נתוני הבדיקה.עבור אינטגרציה של DOM, אסימונים ו- cache, להשאיר גבולות ברורים.ניתן להעביר נתיב אחד ברמת השרת הקיים.

## השוו בין שתי הגרסאות

השוואת כתובת URL ישירה, Back, Tab Focus, טופס שגיאה, ביטול שאילתה, וhydration לאותו קלט.

[דוגמת העברת מסך React](/he/guides/migrate-react/)

[תיעוד הפרויקט](https://react.dev/learn/add-react-to-an-existing-project)

## ספריות וכלים

- [גילוח /ui](/he/migrate/react/shadcn/index.md)
- [Axios](/he/migrate/react/axios/index.md)
- [Playwright](/he/migrate/react/playwright/index.md)
- [חומר UI](/he/migrate/react/mui/index.md)
- [Tailwind CSS](/he/migrate/react/tailwind/index.md)
- [Storybook](/he/migrate/react/storybook/index.md)
- [Zustand](/he/migrate/react/zustand/index.md)
- [תגובה נתב](/he/migrate/react/react-router/index.md)
- [טאןStack Query](/he/migrate/react/tanstack-query/index.md)
- [תגית: Hook Form](/he/migrate/react/react-hook-form/index.md)
- [Zod](/he/migrate/react/zod/index.md)
- [תנועה](/he/migrate/react/motion/index.md)
- [GSAP](/he/migrate/react/gsap/index.md)
- [שולחן טאנק](/he/migrate/react/tanstack-table/index.md)
- [לקוח אפולו](/he/migrate/react/apollo-client/index.md)
- [רדינקס פרימיטיבים](/he/migrate/react/radix/index.md)
- [ספריית בדיקות](/he/migrate/react/react-testing-library/index.md)
- [Redux Toolkit - RTK Query](/he/migrate/react/redux-toolkit/index.md)
- [טאן סטרק וירטואלי](/he/migrate/react/tanstack-virtual/index.md)
