# ButtonGroup

חברו כפתורים סמוכים מבחינה חזותית ושמרו לכל אחד פעולה נפרדת.

פלטפורמות - macOS , Windows והאינטרנט.

[Storybook Controls](/playground/components/button-group/) · [דוגמה:](/playground/embed/components/button-group/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, previous: u64, next: u64) -> Node {
    view! {
        <ButtonGroup>
            <Button key={previous} action={previous} label="Back to"/>
            <Button key={next} action={next} label="Next."/>
        </ButtonGroup>
    }
}
```

## דוגמה

```rust
use ffcrate::{Align, BuiltinIcon, Node, component, hooks::Scope, view};

#[component]
fn button_group(cx: &mut Scope<'_>) -> Node {
    let count = use_state(|| 2_i32);
    let down = on_press(|e| count.update(e, |n| (n - 1).max(0)));
    let up = on_press(|e| count.update(e, |n| n.saturating_add(1)));
    view! {
        <Column align={Align::Center} gap={9.0}>
            <ButtonGroup>
                <Button key={down} action={down} label="Decrease" icon={BuiltinIcon::Minus}/>
                <Button key={up} action={up} label="Increase" icon={BuiltinIcon::Plus}/>
            </ButtonGroup>
            <Text text={format!("Instances: {}", count.get())}/>
        </Column>
    }
}
```

## שיטות

- `new` ( `Iterable<Button>`) - בוטו בסדר קבוצתי חזותי.
- `Button::selected` (`bool`) - מסמן את הכפתור הפעיל כאשר הקבוצה שולטת במצב.

### פעולות הקשורות

הקבוצה מציעה את הכפתורים בשורה אחת עם קצף מינימלי ופינות ישרות.זה מתאים לשינוי בין רשומות או כלי שנקבעו יחד.

### מפתחות ופעולות

כל כפתור קובע מפתח ייחודי ו-ID הפעולה שלך.שמור את מצב הבחירה במודל ולשלוח `selected` כפתור ספציפי.

[Rust API](/api/rust/ffcrate/struct.ButtonGroup.html)
