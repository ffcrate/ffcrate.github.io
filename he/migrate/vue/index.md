# המונחים: FFCrate

העבירו את התבנית, הערכים המחושבים והעוקבים של רכיב Vue לסצנה ולמינויים שלה.

## Migration examples

- [Render a filtered list](/he/migrate/vue/filtered-list/index.md)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `SFC, defineProps, v-if, v-for, slot` | הפונקציה Rust, View!, Node::children |
| `ref(), reactive(), computed()` | `use_state, use_derived, use_memo` |
| `watch, watchEffect, onMounted` | use_effect, מעבד פעולה |
| `v-model, defineEmits` | `Field, Change, State::set` |
| `provide/inject, Pinia` | כתובת <T>, שירותים, חנות חיצונית |
| `Vue Router, RouterView, route.params` | `file_routes!, render_layouts, recognize` |
| `Transition, Teleport, template refs` | `Transition, Portal, ElementRef` |

## הסבת התכונה

להעביר מסך אחד לאותה נתוני קלט.

### תבניות, אביזרים וחטים

Pass a title and an urgent flag. Both rows show the title and add Urgent only when the flag is true.

```vue
<script setup lang="ts">
defineProps<{ title: string; urgent: boolean }>();
</script>
<template>
  <div style="display: flex; align-items: center; gap: 8px">
    <span>{{ title }}</span>
    <span v-if="urgent">Urgent</span>
  </div>
</template>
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

### ref, reactive and Computed

להרכיב את אובייקטים Proxy על ידי ערכים מפורשים. Derivatives מחושב מחדש על ידי קלטות שנצפו, עבור memoization, להעביר את התלות השווה.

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

משנה את השאילתה ואת הרשימה החיצונית בנפרד כדי לבדוק את הרלוונטיות של התוצאה.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

### מבקרים ומעגל חיים

בנפרד את התצפיות הדרושות לסנכרון מהשינוי של המודל על ידי האירוע, ציין את התלות והנקה במפורש. Vue flush תזמון מועבר לגבול התואם של המארח.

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

Switch את השלט פעמיים ולוודא שהמנוי הקודם נסוג.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

### קלט דו-צדדי ונפלט

הגדר ערך ממדינה וכתוב שינוי לאותו מקור, לבטא את האירוע הציבורי של הילד שלך עם מזהה פעולה או קלט מטפל קל.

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

Type טקסט, לעדכן את הערך מהמודל, לבדוק לאפסה ושגיאה.

### אזורי סטטוס ומימוש

לקבלת תצוגה תגובתית, השתמש ב-Context או במנוי תמונה.הטמעת שירותים על פני שטח מתואם ולשמור על אותו גבול בעת ביצוע ומשלוח.

`context.rs`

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

**בדיקת השינויים**

פותח שני אזורים מזוינים ומשווים את מה שחשוב.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

### המונחים: pathrView

להסיר שמות וקטעים דינמיים לפני העברת משמרות והורדה מסונכרונית מועברת כמו מעברים, כל אחד עם מדינתו הזמנית.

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

בדוק עבור כניסה ישירה, מזהה לא חוקי, חזרה ופנייה.

### העברה, Teleport ו- DOM refs

תכנון השכבות והמעברים של המראה.העברה של צומת אחד דורשת התאמה גלובלית, וההתמקדות מכוונת ל- ElementRef.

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

פותח את הטופס באמצעות ה-Teleport המקביל ובדוק את המיקוד ואת הטיוטה.

[תיעוד הדוגמה](/he/libraries/layers/)

55,275 כוכבי GitHub ב 2026-12-04. [מקור אינדיקטור](https://github.com/vuejs/core)

## השוואה ל־FFCrate

### דפוסים ומעמד

#### `Vue`

SFC Vue אוספת את התבנית, תסריט וסגנונות רכיב.קישורים תגובתיים מעורבים חישוב ומנויים.

[תיעוד הפרויקט](https://vuejs.org/guide/scaling-up/sfc.html)

#### FFCrate

FFCrate אוספת סימון ואירועים בתפקוד Rust, אשר ניתן לבטא על ידי ווים או סצנה מפורשת עם קלט מתואם עבור שולחן העבודה ואינטרנט.

[תיעוד FFCrate](/he/libraries/hooks/)

### ערכת נושא ופריסה

#### `Vue`

Vue משתמשת בתכונות, בכיתה והיקף CSS בתוך SFC.

[תיעוד הפרויקט](https://vuejs.org/guide/essentials/class-and-style.html)

#### FFCrate

תפקידים סימניים ו- FFCrate Rust כיתות להגדיר לוח נפוץ ופריסה. Native ודפדפנים מארחים לקרוא את אותם אסימוני הפרויקט.

[תיעוד FFCrate](/he/guides/styling/)

## תעדו את ההתנהגות המקורית

בחר רכיב עם v-מודל, חריצים, מכווצים וצופים. Remove את סדר השיחות ולבדוק איפה השעון מבצע I/O.

## הסבת התצוגה

להחליף את הסימון SFC עם נוף! או Node. חריצים להיות שם טיעונים או Node, V-מודל הופך אירוע וערך מודל, כפי שנקבע הופך הפונקציה Rust או use_memo.

## נתונים ומארח

אחזקה בטוחה של ההון במודל, להעביר מנויים ל- use_effect עם ניקוי.Replace scaled CSS עם ערכת הנושא וסגנונות מפורשים.פריד נתב Vue ו- Pinia על ידי החוזים שלהם.

## השוו בין שתי הגרסאות

בדוק מחדש, להרוס מנויים, לערוך באמצעות IME, משמרי נתיב, וללכת ישירות אל כתובת ה-URL הקן.

[תיעוד הפרויקט](https://vuejs.org/guide/introduction.html)

## ספריות וכלים

- [Axios](/he/migrate/vue/axios/index.md)
- [Vite](/he/migrate/vue/vite/index.md)
- [Nuxt ו Nitro](/he/migrate/vue/nuxt/index.md)
- [טאןStack Query](/he/migrate/vue/tanstack-query/index.md)
- [Vuetify](/he/migrate/vue/vuetify/index.md)
- [GSAP](/he/migrate/vue/gsap/index.md)
- [שולחן טאנק](/he/migrate/vue/tanstack-table/index.md)
- [VueUse](/he/migrate/vue/vueuse/index.md)
- [המונחים:](/he/migrate/vue/vitest/index.md)
- [Pinia](/he/migrate/vue/pinia/index.md)
- [PrimeVue](/he/migrate/vue/primevue/index.md)
- [VeeValidate](/he/migrate/vue/vee-validate/index.md)
- [טאן סטרק וירטואלי](/he/migrate/vue/tanstack-virtual/index.md)
- [Vue Laner](/he/migrate/vue/vue-router/index.md)
- [Vue I18n](/he/migrate/vue/vue-i18n/index.md)
