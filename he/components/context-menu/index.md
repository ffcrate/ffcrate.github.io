# ContextMenu

פתחו תפריט ליד הסמן והשאירו תפריט משנה פתוח כל עוד הסמן נע אליו.

הפלטפורמות הן macOS, Windows ו- Canvas/Wasm.

[Storybook Controls](/playground/components/context-menu/) · [דוגמה:](/playground/embed/components/context-menu/)

## JSX

```rust
use ffcrate::{ContextMenu, MenuItem, Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>) -> Node {
    let export = on_press(|e| e.model.set("export", "csv"));
    let actions = ContextMenu::new([MenuItem::action("Download the CSV", export)]);
    view! { <Column context_menu={actions} class="p-4"><Text text="Report"/></Column> }
}
```

## דוגמה

```rust
use ffcrate::{ColorRole, ContextMenu, MenuItem, Node, component, hooks::Scope, view};

#[component]
fn context_menu(cx: &mut Scope<'_>) -> Node {
    let status = use_state(|| String::from("Select the format of download"));
    let csv = on_press(|e| {
        status.set(e, String::from("CSV format selected"))
    });
    let menu = ContextMenu::new([MenuItem::submenu("Export", [MenuItem::action("CSV", csv)])]);
    view! {
        <Column height={96.0} padding={13.0} gap={6.0} radius={8.0}
                background_role={ColorRole::AccentSoft} context_menu={menu}>
            <Text text="Right click on the report"/>
            <Text text={status.get().as_str()}/>
        </Column>
    }
}
```

## שיטות

- `ContextMenu::new` (`Iterable<MenuItem>`) - פריטים ברמה הגבוהה ביותר.
- `MenuItem::action / submenu` (`(Text, u64) / (Text, points)`) – פעולה של סצנה או קבוצה מזוינת.
- `style` (`MenuStyle`) - צבעים וגיאומטריה של התפריט הילידים.

### קבוצות ופעולות השקעה

Link המניין לאזור או רשומה.השתמש `MenuItem::submenu` עבור קבוצת הפקודות ו `separator` עבור הפרדה חזותית.בדוגמה, המניין נפתח עם כפתור העכבר הימני.

### הוראות ומקלדת

התפריט שומר על החלפת פתוח כל עוד המדד עובר לנקודות שנכנסו בדוגמה.הנורה עוזבת את המוקד, Enter מבצעת את הפעולה, Escape סגור את התפריט.

[Rust API](/api/rust/ffcrate/struct.ContextMenu.html)
