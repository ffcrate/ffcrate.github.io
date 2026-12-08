# Vue I18n FFCrate

ארכיון תגיות: Partial Cover

2,723 GitHub כוכבים ב 2026-12-04. [מקור אינדיקטור](https://github.com/intlify/vue-i18n)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `createI18n, t, plural, fallbackLocale` | המונחים: Catalog and Plural |
| `d(), n(), locale.value, lazy messages` | מקומי ותצלום של הגדרות |

## הסבת התכונה

ייצוא הודעות מפתח, ערכים מובנים וכללים פלורליים / select.תתאים את התבנית למנהל ffcrate-i18n, לשמור על טיפות שפה ופורמט תאריך.

### קטלוגים, נפילה ופלורלי

שים את המפתחות בספריה אמינה, השווה את צורות פלורליות ואת הנפילה לתרגומים החסרים.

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

בדוק 0, 1, 2 ו-5 ואת תג המקומי הלא מוכר.

### פורמטים ודינמיים מקומיים

התאריך והמספר מעוצבים על ידי המקומיים הנוכחיים כדי לשנות את השפה, לעבור את הספק ואת הגרסה האדורית לאחר ההורדה.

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

משנה את האזור עם שדה עריכה פתוח ולבדוק את הקלט.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

## בדקו את התוצאה

בדוק את פורסי, פלורלי בערבית, חוסר בתבנית מפתח ומשתנה בכל מקום.

## במה FFCrate תומך

פורמט הודעה וקישוריות שפה עצלנית צריכים להיות מתואמים. ICU / plug-ins אינם מיובאים באופן אוטומטי.

[תיעוד FFCrate](/he/api/#ffcrate-i18n) · [מקור ראשוני](https://vue-i18n.intlify.dev/guide/)
