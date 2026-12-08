# ngx-translate FFCrate

ארכיון תגיות: Partial Cover

4,660 כוכבי GitHub ב 2026-12-04. [מקור אינדיקטור](https://github.com/ngx-translate/core)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `TranslateService, TranslateLoader` | מקומי וקטלוג |
| `translate pipe, onLangChange, instant` | המונחים <Locale> and theנצנצ'נד |

## הסבת התכונה

הזיזו את המפתחות, שפה נופלת והחלפה למנהלי FFCrate. Switch את המקומי למדינה של היישום.

### ג'ייסון דירקטורים ו-Fallback

שים את המפתחות בקטלוג אתה בודק וחוסך את הכלל הנופל.לשפות ההורדה, לשנות את התמונה הפעילה לאחר שקיבלת את הבמאי.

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

בדוק את המפתח החסר ואת תג ללא תמיכה.

### צינורות והחלפת שפה

להחליף את הצינור עם פונקציה מפורמטיקה מתוך ההקשר.שינוי השפה מעדכן את החתימות המשויכות והשדה.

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

Switch את השפה עם הצורה הפעילה ו- Check.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

## בדקו את התוצאה

בדוק את שינוי השפה במהלך דיאלוג פתוח, חסר מפתח, ואת כיוון RTL.

## במה FFCrate תומך

הורדות ומטפלים של תרגומים חסרים מועברים כחוזה הסתגלות.

[תיעוד FFCrate](/he/api/#ffcrate-i18n) · [מקור ראשוני](https://ngx-translate.org/)
