# Select

Ищите по группам вариантов и выбирайте один или несколько. Кнопку открытия можно настроить.

Платформы — macOS, Windows и веб.

[Storybook Контроль](/playground/components/select/) · [Встроенный пример](/playground/embed/components/select/)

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

## Пример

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

## Методы

- `new` (`(key, action, label, &[SelectOption])`) — Ключ, действие, подпись и доступные варианты.
- `multiple / searchable` (`bool`) — Режим выбора нескольких записей и поле фильтра.
- `clearable / counter` (`bool`) — Очистка выбранных значений и счётчик.
- `popup_width / max_list_height` (`f32`) — Ширина панели и высота списка внутри неё.
- `trigger / search_field / selected_content` (`impl Into<Node>`) — Содержимое отдельных слотов и замена кнопки.
- `render / update` (`SelectState / Action and window commands`) — Проекция состояния и обработка событий селектора.

### Один или несколько вариантов

Дайте каждому `SelectOption` постоянный числовой ID. Сгруппируйте соседние варианты через `group`, добавьте синонимы в `keywords` и включите счётчик, если пользователю важно видеть число выбранных записей.

### Состояние и события

Загрузите `SelectState` по окну и ключу Select. В `Scene::update` передайте событие и очередь команд в `Select::update`, затем сохраните новое состояние. Используйте `selected()` для фильтрации списка или сохранения формы.

### Своя кнопка, поиск и строки

`trigger` задаёт собственный Pressable, `search_field` настраивает однострочное поле, а `selected_content` заменяет содержимое стандартной кнопки. `SelectOption::content` и `height` позволяют добавить значок, подпись и вторую строку.

### Клавиатура и пустой результат

Перемещайтесь стрелками, выбирайте Enter и закрывайте Escape. Отключённые пункты пропускаются. Для пустого поиска можно передать отдельную разметку через `empty_content`.

[Rust API](/api/rust/ffcrate/struct.Select.html)
