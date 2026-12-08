# Select

חפשו בקבוצות אפשרויות ובחרו אחת או יותר עם פקד פתיחה שאפשר להתאים.

פלטפורמות - macOS , Windows והאינטרנט.

[Storybook Controls](/playground/components/select/) · [דוגמה:](/playground/embed/components/select/)

## JSX

```rust
use ffcrate::{ActionKind, Node, Select, SelectOption, SelectState, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, options: &[SelectOption]) -> Node {
    let key = cx.action("projects");
    let picker = Select::new(key, cx.action("choose"), "The car", options).multiple(true);
    // All event kinds use the picker's action ID.
    for kind in [ActionKind::Press, ActionKind::Change, ActionKind::ItemPress, ActionKind::Key] {
        cx.on("choose", kind, |e| {
            let mut state = SelectState::load(e.model, e.action.window, key);
            if picker.update(&mut state, e.action, e.commands) {
                state.store(e.model, e.action.window, key);
            }
        });
    }
    let state = SelectState::load(cx.model(), cx.window(), key);
    view! { <Select control={picker} state={&state}/> }
}
```

## דוגמה

```rust
use ffcrate::{ActionKind, Node, Select, SelectOption, SelectState, hooks::Scope, view};

fn select(cx: &mut Scope<'_>) -> Node {
    let key = cx.action("lines");
    let options = [
        SelectOption::new(1, "Design"),
        SelectOption::new(2, "Research"),
        SelectOption::new(3, "Writing"),
    ];
    let picker = Select::new(key, cx.action("choose"), "Category", &options).searchable(true);
    // The picker routes every event kind to the same action ID.
    for kind in [
        ActionKind::Press,
        ActionKind::Change,
        ActionKind::ItemPress,
        ActionKind::Key,
    ] {
        cx.on("choose", kind, |e| {
            let mut state = SelectState::load(e.model, e.action.window, key);
            if picker.update(&mut state, e.action, e.commands) {
                state.store(e.model, e.action.window, key);
            }
        });
    }
    let state = SelectState::load(cx.model(), cx.window(), key);
    view! { <Select control={picker} state={&state}/> }
}
```

## שיטות

- `new` (`(key, action, label, &[SelectOption])`) - מפתח, פעולה, חתימה ואפשרויות זמינות.
- `multiple / searchable` ( `bool`) - מצב בחירת ערכים מרובים ושדה סינון.
- `clearable / counter` (`bool`) - זיוף ערכים נבחרים ודלפק.
- `popup_width / max_list_height` (`f32`) - רוחב הפאנל וגובה הרשימה בתוכו.
- `trigger / search_field / selected_content` (`impl Into<Node>`) - התוכן של חריצים בודדים והחלפת כפתור.
- `render / update` ( `SelectState / Action and window commands`) - הקרנה של סטטוס ועיבוד אירועים של הבוחר.

### אחת או יותר אפשרויות

תנו לכל `SelectOption` מזהה מספרי קבוע. קבצו אפשרויות סמוכות באמצעות `group` והוסיפו מילים נרדפות ל־`keywords`. הפעילו מונה כדי להציג כמה אפשרויות נבחרו.

### מצב ואירועים

טעינה `SelectState` באמצעות החלון ו Select מפתחות. ב `Scene::update`, עבר את האירוע וההוראה קווי ל `Select::update` ולשמור את המצב החדש. קרא `selected()` כדי לסנן את הרשימה או לשמור את הטופס.

### הכפתור שלך, חיפוש וקו

`trigger` מספקת אישית Pressable, `search_field` מגדירה את הכניסה חד-קו, ו `selected_content` מחליפה את התוכן של הכפתור הנדרש. `SelectOption::content` ו `height` יכול להציג אקנה, תווית ושורה שנייה.

### תוצאות וטעות

בעת העברת המפרשים, בחר כניסה וסגור הימנעות.נקודות סגורות נעלמות.לחיפוש ריק, ניתן להעביר סימן נפרד דרך `empty_content`.

[Rust API](/api/rust/ffcrate/struct.Select.html)
