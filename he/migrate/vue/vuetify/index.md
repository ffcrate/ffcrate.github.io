# המונחים: FFCrate

ארכיון תגיות: Partial Cover

41,048 GitHub כוכבים ב 2026-12-04. [מקור אינדיקטור](https://github.com/vuetifyjs/vuetify)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `v-container, v-row, v-col, useDisplay` | אתר אינטרנט, ColorRole and Viewport |
| `v-text-field, v-dialog, v-menu` | `Field, Dialog, Popup/Popover` |

## הסבת התכונה

Recode תפקידים וגדלים, מודל V-מודל לערך ופעולה, v-data-table to ffcrate-table . Composite פופובר ותפריט מתאספים מחדש עם שכבה ושליטה.

### נושא, נושאים ושבר

העברות ונקודות מעבר למרחב העבודה, לקחת את אסימוני התפקידים הסימניים.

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

צ'ק מעבר מאחד לשני עמודות ולשנות את הנושא.

[תיעוד הדוגמה](/he/libraries/layout/)

### שדות, דילוג ו-VMenu

שכבת פתיחה וערך שדה נקבעים על ידי המדינה.חסוך תוויות מפורשות, מוגבלות ובריחה.

`dialog.rs`

```rust
use ffcrate::{GlobalId, Node, component, hooks::Scope, view};

#[component]
fn dialog(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let show = on_press(|e| open.set(e, true));
    let close = on_press(|e| open.set(e, false));
    let layer = (*open.get()).then(|| {
        view! {
            <Dialog id={GlobalId::new(30)} title="Check the report?" on_dismiss={close}>
                <Button key={close} action={close} label="Done"/>
            </Dialog>
        }
    });
    view! {
        <View class="items-center">
            <Button key={show} action={show} label="Check the report" />
            {layer}
        </View>
    }
}
```

**בדיקת השינויים**

השוואת מיקוד וסגירה עם לחיצה על חיצוני.

[תיעוד הדוגמה](/he/components/dialog/)

## בדקו את התוצאה

השוואת שגיאות שדה, ניווט מקלדת, מיון וצפיפות תגובה.

## במה FFCrate תומך

גנרטור נושא והרכיבים החומריים מתנהגים אחרת, ואתה צריך תמונות לכל נושא.

[תיעוד FFCrate](/he/libraries/controls/) · [מקור ראשוני](https://vuetifyjs.com/en/)
