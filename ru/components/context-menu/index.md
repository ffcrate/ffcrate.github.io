# ContextMenu

Откройте контекстное меню у указателя. Подменю остаётся видимым, пока указатель движется к нему.

Платформы — macOS, Windows и Canvas/Wasm.

[Storybook Контроль](/playground/components/context-menu/) · [Встроенный пример](/playground/embed/components/context-menu/)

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

## Пример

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

## Методы

- `ContextMenu::new` (`Iterable<MenuItem>`) — Пункты верхнего уровня.
- `MenuItem::action / submenu` (`(Text, u64) / (Text, points)`) — Действие сцены или вложенная группа.
- `style` (`MenuStyle`) — Цвета и геометрия нативного меню.

### Группы и вложенные действия

Привяжите меню к области или записи. Используйте `MenuItem::submenu` для группы команд и `separator` для визуального разделения. В примере меню открывается правой кнопкой мыши.

### Наведение и клавиатура

Меню сохраняет открытое подменю, пока указатель движется к вложенным пунктам по диагонали. Стрелки перемещают фокус, Enter выполняет действие, Escape закрывает меню.

[Rust API](/api/rust/ffcrate/struct.ContextMenu.html)
