# FFCrate

הסבו מצב וערכים נגזרים מ־Svelte, ואז בדקו את הנתיב, הטופס והטעינה של SvelteKit.

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `$state, $derived, $effect` | `use_state, use_derived, use_effect` |
| `{#if}, {#each ... (id)}, {@render}` | Node::children , המפעל ירד |
| `bind:value, onclick, component prop` | `Field, Change, HookEvent` |
| `writable, derived, setContext` | `StoreSignal, use_context` |
| `+page, +layout, load, form actions` | כתובת: SSR, Server APIs |
| `transition:, animate:flip` | `Motion, Hero, Presence` |

## הסבת התכונה

להעביר מסך אחד לאותה נתוני קלט.

### מדינה תגובתית ונגזרה

Pass the same box count to both views. The text is derived from that input.

```svelte
<script lang="ts">
  let { boxes }: { boxes: number } = $props();
  let pieces = $derived(boxes * 12);
</script>
<p>{pieces} pieces</p>
```

`pieces.rs`

```rust
fn pieces(boxes: u32) -> ffcrate::Node {
    ffcrate::view! { <Text text={format!("{} pieces", boxes * 12)}/> }
}
```

**בדיקת השינויים**

Pass 6 and then 7 boxes. Check for 72 pieces and 84 pieces.

### המונחים: all and snippets

תאר את הענפים של Rust רגיל ולשמור את המפתח של כל אלמנט. Snippet כתפקוד כאשר הילד צריך להיות בנוי מאוחר יותר.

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

הכנס וסידור מחדש את השורה, בדוק את הטקסט והמפתח הנוכחי שלה.

### המונחים: value and Events

החלפת התקשורת הדו-זמנית עם הערך מהמודל ומשתנה השינוי צריך לגרום לאותו טקסט כמו קלט המשתמש.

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

בדוק את עדכון השדה לאחר איפוס התוכנית.

### חנויות והקשרים

תאר את הטופס ואת מחזור המנוי. השתמש בקונטקסט עבור האזור האלכסוני, חנות חיצונית למקור הכללי.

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

שני צרכנים רואים תיקון אחד, הצרכן המרוחק מפסיק לקבל עדכונים.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

### טעינה, פעולות וריצה

העברת מסלולי קבצים ו-HTTP סטטוסים. טפסים פעולות לעזוב את מעבד השרת, ולספק ללקוח חוזה תוצאה וטעייה.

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

לבדוק את הכניסה הישירה, חזרה וחזרה על טופס לאחר 422.

### מעברים ואנימציה מקומית

לבטל את המעבר של המראה, תנועה בין תנוחות וסידור מחדש את הרשימה.חסוך את מצב התנועה מופחתת ומשך ניהולי.

`animation.rs`

```rust
use ffcrate::{Animate, ColorRole, Easing, Node, Transition, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let toggle = on_press(|e| open.update(e, |value| !value));
    let width = if *open.get() { 210.0 } else { 42.0 };
    let motion = Transition::new(Animate::Width, 260).easing(Easing::EaseInOut);

    view! {
        <Column align={ffcrate::Align::Start} gap={12.0}>
            <Spacer key={31} width={width} height={40.0} radius={8.0}
                    background_role={ColorRole::Accent} transition={motion}/>
            <Button key={toggle} action={toggle} label="Expand / collapse"/>
        </Column>
    }
}
```

**בדיקת השינויים**

השווה את החשיפה המהירה, הפוך וסדר של האלמנטים.

[תיעוד הדוגמה](/he/libraries/animation/)

90,200 GitHub - כוכבי קטיפה 2026-12-04. [מקור אינדיקטור](https://github.com/sveltejs/svelte)

## השוואה ל־FFCrate

### פעילות מחדש מקומית

#### `Svelte / SvelteKit`

Svelte משתמשת לרוץ עבור המדינה, חישוב ואפקטים רכיב.

[תיעוד הפרויקט](https://svelte.dev/docs/svelte/what-are-runes)

#### FFCrate

FFCrate מציע Rust -hooks עם סוגים ומצב סצנה עם עדכון ברור.האירועים ניתן לבצע ב- Testkit ובחלון המערכת.

[תיעוד FFCrate](/he/libraries/hooks/)

### תפוקה Server

#### `Svelte / SvelteKit`

SvelteKit קישורים פריסה, דף נתונים ודרכים עבור SSR.

[תיעוד הפרויקט](https://svelte.dev/docs/kit/introduction)

#### FFCrate

FFCrate משתמשת סצנה נפוצה Rust עבור HTML, DOM / Wasm ויישומים מקומיים. , לייצא אינטרנט סטטי כולל שיגור לא מקוון.

[תיעוד FFCrate](/he/guides/web/)

## תעדו את ההתנהגות המקורית

לזהות אביזרים, snippets ו מחייב, $ מדינה / $derived / $ אפקט, עומס ו דף פעולות. למדוד את הטופס כאשר להגיש עם וללא JS.

## הסבת התצוגה

השווה מדינה למודל או use_state, הנגזרת ל- use_memo, אפקט use_effect לאחר ביצוע הזינוק הם קלטי Node, מעברים הם תנועה.

## נתונים ומארח

השאירו +Page.server ויצור פעולות בשרת הישן.העברה הקלדה נתונים ל-SSR ו- נתב.שיקום צורת הילידים והפניית מדיניות.

## השוו בין שתי הגרסאות

בדוק טופס כפול, שגיאה לדלג, מיקוד / הפחתה ויחסי HTML לפני הייבשות.

[תיעוד הפרויקט](https://svelte.dev/docs/kit/introduction)

## ספריות וכלים

- [Playwright](/he/migrate/svelte/playwright/index.md)
- [Tailwind CSS](/he/migrate/svelte/tailwind/index.md)
- [Vite](/he/migrate/svelte/vite/index.md)
- [GSAP](/he/migrate/svelte/gsap/index.md)
- [SvelteKit](/he/migrate/svelte/sveltekit/index.md)
- [המונחים:](/he/migrate/svelte/vitest/index.md)
- [svelte-i18n](/he/migrate/svelte/svelte-i18n/index.md)
