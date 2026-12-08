# Pressable

Сделайте своё содержимое интерактивным для нажатий и активации с клавиатуры.

Платформы — macOS, Windows и веб.

[Storybook Контроль](/playground/components/pressable/) · [Встроенный пример](/playground/embed/components/pressable/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let count = use_state(|| 0_u32);
    let press = on_press(|e| count.update(e, |n| n.saturating_add(1)));
    view! { <Pressable key={press} action={press} class="p-3 rounded-lg bg-control ripple">
        <Text text={format!("Press: {}", count.get())}/>
    </Pressable> }
}
```

## Пример

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn pressable(cx: &mut Scope<'_>) -> Node {
    let done = use_state(|| false);
    let confirm = on_press(|e| done.update(e, |checked| !checked));
    let note = if *done.get() {
        "Verified"
    } else {
        "Press the card."
    };
    view! {
        <Pressable key={confirm} action={confirm} class="p-3 bg-accent-soft rounded-lg ripple">
            <Text text={note}/>
        </Pressable>
    }
}
```

## Методы

- `action` (`u64`) — Действие при активации указателем или клавиатурой.
- `enabled` (`bool`) — Участвует ли узел в обработке действий.
- `ripple` (`Color`) — Цвет эффекта нажатия. Токен `ripple` выбирает его по теме.

### Произвольное содержимое

Сделайте кликабельную карточку с изображением и двумя подписями. Добавьте явное имя через `accessible_name`, если видимый текст отсутствует или неоднозначен.

### Нажатие и жесты

Обрабатывайте `Press` в сцене. Нажатие подтверждается при отпускании указателя. Прокручиваемый родитель забирает начавшееся перетаскивание. Для порогов и отдельных фаз подключите GestureDetector.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.pressable)
