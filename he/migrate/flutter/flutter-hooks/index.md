# FFCrate

ארכיון תגיות: Partial Cover

3,327 GitHub כוכבים ב 2026-12-4. [מקור אינדיקטור](https://github.com/rrousselGit/flutter_hooks)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `HookWidget, useState, useMemoized` | `Scope, use_state, use_memo` |
| `useEffect, useTextEditingController` | use_effect , ElementRef וניקוי |

## הסבת התכונה

הזיזו את השימוש ב-state/useMemoized/useEffect/useRef כמתוכנן. AnimationController, ScrollController ובעלי המיקוד מוחלפים ממשקי פלטפורמת FFCrate.

### הוק וידג'ט, שימוש במצב והשימוש ב-Memoized

להחליף את אחסון ההזמנה עם חריצים בשם, בהתאם אם אתה פונה על כל קלטות משתנות.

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

הוסף צומת ראייה חדש ולבדוק את המצב הישן.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

### שימוש ב-Effect, בקר ופירוק

חלקו את בקר הקלט על ידי ערך שדה ופקודות מנחה הכרחיות, קשרו את ניקוי המנוי החיצוני כדי להשפיע.

`use_element_ref.rs`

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

**בדיקת השינויים**

Check Focus ולא מנויים לאחר שעזב.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

## בדקו את התוצאה

בדוק את רצף של אפקטים, ניקוי ושימוש של ref לאחר unpreting.

## במה FFCrate תומך

זה לא תואם את Dart ws ו רמקולים מוכנים.

[תיעוד FFCrate](/he/libraries/hooks/) · [מקור ראשוני](https://pub.dev/packages/flutter_hooks)
