# Portal

העבירו תוכן מחובר לשכבה באותו חלון ושמרו את מצבו באמצעות GlobalId יציב.

פלטפורמות - macOS , Windows והאינטרנט.

[Storybook Controls](/playground/components/portal/) · [דוגמה:](/playground/embed/components/portal/)

## JSX

```rust
use ffcrate::{GlobalId, Layer, Node, Placement, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, anchor: u64, floating: bool, editor: Node) -> Node {
    let id = GlobalId::new(cx.action("editor"));
    let layer = floating.then(|| Layer::anchored(anchor, Placement::Below));
    view! { <Portal id={id} layer={layer}>{editor}</Portal> }
}
```

## דוגמה

```rust
use ffcrate::{Align, GlobalId, Layer, Node, Placement, component, hooks::Scope, view};

#[component]
fn portal(cx: &mut Scope<'_>) -> Node {
    let floating = use_state(|| false);
    let move_it = on_press(|e| floating.update(e, |value| !value));
    let layer = (*floating.get()).then(|| Layer::anchored(move_it, Placement::Below));
    view! {
        <Column align={Align::Center} gap={12.0}>
            <Button key={move_it} action={move_it} label="Moving the field"/>
            <Portal id={GlobalId::new(34)} layer={layer}>
                <Input key={33} width={205.0} placeholder="Blackness at transfer"/>
            </Portal>
        </Column>
    }
}
```

## שיטות

- `new` ( `(GlobalId, impl Into<Node>)`) - מזהה תת-קרקעי נייד ותכנים.
- `layer` ( `Layer`) – Output בשכבה שנקבעה מראש.
- `Layer::anchored / Layer::centered` (`(u64, Placement) / ()`) - מיקום ביחס לעגן או למרכז החלון.

### העברת העריכה הקיימת

כניסת את בלק ג'ק, העברת אותו לתוך שכבה וחזרה. שמור את אותו `GlobalId` ואת המפתחות בתוך הרכבת התחתית. איזה ענף של הסצנה הוא עכשיו ליצור Portal, יכול להשתנות.

### גבול זהות

אחד `GlobalId` מציין עץ תת-קרקעי אחד בחלון Select מקום היציאה אחד בתמונה `Layer::anchored` מחבר את תוכן היציאה עם השטיח, ו `Layer::centered` ממוקם במרכז.

[Rust API](/api/rust/ffcrate/struct.Portal.html)
