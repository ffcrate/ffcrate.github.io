# FFCrate

ארכיון תגיות: Partial Cover

1,378 כוכבי GitHub ב-2026-12-04. [מקור אינדיקטור](https://github.com/kaisermann/svelte-i18n)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `init, addMessages, $format` | מקומי, קטלוג ומקומית Fallback |
| `locale.set, waitLocale, dictionary` | תצלום ותמונה מעלה |

## הסבת התכונה

להעביר את יומני המסר שלך, חנות מקומית, וירידה למנהלי FFCrate, ולהגדיר את תבנית ההחלפה, מטבעות, תאריכים ושפה של מסגרת SSR הראשונה.

### רישום ופורמט

שמור את מפתחות שם וירידה.בדוק את הצורות השונות של המספר באמצעות תיקונים ישנים.

`locale.rs`

```rust
#[cfg(feature = "i18n")]
use ffcrate::i18n::Locale;

#[cfg(feature = "i18n")]
fn format_count(preferred: &[&str], fallback: Locale, total: i64) -> String {
    let locale = Locale::choose(preferred.iter().copied(), fallback);
    locale.integer(total)
}
```

**בדיקת השינויים**

פתח את הדף בשתי שפות ובדוק את המספרים.

### שינוי הודעות מקומיות וזיכרון

לעדכן את האזור ברגע שהמילון מוכן.עבור SSR, להעביר את המקום הראשון יחד עם הנתונים כדי להימנע משינוי החתימה בעת ייבוש.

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

פותח את ה-HTML הראשון בשפה הרצויה ולשנות את המקומיים מהצורה.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

## בדקו את התוצאה

בדקו את השפה כאשר נכנסים ישירות אל כתובת ה-URL ולאחר הורדת Wasm, הוסיפו את מבחן ה-RTL, ריבוי ומפתח לא ידוע.

## במה FFCrate תומך

עבור הודעות מורכבות, הראשון להתאים את הסינמס המקורי ICU עם פורמטים גרפיים מקומיים.

[תיעוד FFCrate](/he/api/#ffcrate-i18n) · [מקור ראשוני](https://github.com/kaisermann/svelte-i18n)
