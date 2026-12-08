# MenuBarExtra

פתחו לוח אפליקציה מסרגל התפריטים של macOS או מאזור ההודעות של Windows.

הפלטפורמות הן macOS ו- Windows.

[Storybook Controls](/playground/components/menu-bar-extra/) · [דוגמה:](/playground/embed/components/menu-bar-extra/)

## JSX

```rust
use ffcrate::{Node, WindowSpec, component, desktop::Application, desktop::MenuBarExtra, hooks::ComponentScene, hooks::Scope, view};

#[component]
fn status(_cx: &mut Scope<'_>) -> Node {
    view! { <Text text="Project Atlas is active"/> }
}

fn run() -> Result<(), String> {
    let panel = WindowSpec::new("state", "status", 230, 100);
    Application::new(ComponentScene::new(49, status))
        .menu_bar_extra(MenuBarExtra::new("Line status", panel))
        .run(WindowSpec::new("Activity", "main", 480, 320))
}
```

## דוגמה

```rust
use super::{example_parameter, store_key};
use ffcrate::{Align, ButtonVariant, ColorRole, GlobalId, Node, component, hooks::Scope, view};

#[component]
fn menu_bar_extra(cx: &mut Scope<'_>) -> Node {
    let open = knob(cx, "menu-bar-extra", "status-open") == "on";
    let toggle = on_press(|e| {
        let open =
            example_parameter(e.model, e.action.window, "menu-bar-extra", "status-open") == "on";
        e.model.set(
            store_key(e.action.window, "menu-bar-extra", "status-open"),
            if open { ":off" } else { ":on" },
        );
    });
    let bar = view! {
        <Row align={Align::Center} gap={6.0} padding={8.0} radius={8.0} background_role={ColorRole::Control}>
            <Text text="Status panel"/>
            <Spacer flex={1.0}/>
            <Button key={toggle} action={toggle} label="Project Atlas" variant={ButtonVariant::Ghost}
                    leading={Node::spacer().width(8.0).height(8.0).radius(4.0).background_role(ColorRole::Positive)}/>
        </Row>
    };
    let panel = open.then(|| view! {
        <Popover id={GlobalId::new(40)} anchor={toggle} label="Status panel" on_dismiss={toggle}>
            <Column gap={8.0}>
                <Text text="Project Atlas is active"/>
                <Button key={43} action={toggle} label="Hide"/>
            </Column>
        </Popover>
    });
    view! { <View>{bar}{panel}</View> }
}
```

## שיטות

- `new` (`(title, WindowSpec)`) – שם יחידת המערכת והחלון לתכנים שלה.
- `icon` (`impl Into<PathBuf>`) - הדרך לדימוי AppKit או ICO עבור Windows.
- `Application::menu_bar_extra` ( `MenuBarExtra`) – מתעד את סמל המערכת במארח הילידים.

### מערכת App Panel

רשום `MenuBarExtra` עם `menu_bar_extra`.לחץ על האייקון של המערכת פותח חלון עם הסצנה FFCrate שאתה מספק.

### רץ אחרי החלון נסגר

`Worker` השירותים ממשיכים לפעול בזמן שהאפליקציה נשארת פעילה באזור המערכת.הוספת פעולה להסרת התפריט כדי שהמשתמשים יוכלו לצאת מהאפליקציה.

[Rust API](/api/rust/ffcrate/desktop/struct.MenuBarExtra.html)
