# Встроенный Slint / встроенная графика → FFCrate

API и стандарты · Нужно добавить

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `no_std, Display, Platform` | внешний Canvas host и протокол ввода |
| `DrawTarget, dirty region` | Canvas, ограничение области композиции |

## Как перенести

Выберите дисплей, RAM, input и частоту кадров. Каталог Rust оставьте без std там, где он это поддерживает, определите собственный Canvas и pipeline кадров, затем перенесите один маленький экран.

### Ввод, дисплей и память

Зафиксируйте ABI дисплея, типы ввода и бюджет памяти. Отберите один экран до миграции всего приложения.

`host_command.rs`

```rust
enum Command {
    OpenOrder(u64),
    Cancel,
}

fn decode(name: &str, payload: &str) -> Option<Command> {
    match name {
        "open-order" => Some(Command::OpenOrder(payload.parse().ok()?)),
        "cancel" if payload.is_empty() => Some(Command::Cancel),
        _ => None,
    }
}
```

**Что проверить**

Измерьте память и latency ввода на конкретном устройстве.

### Пиксельный вывод и частичные обновления

Сопоставьте координаты, размеры и области обновления. При отсутствии готового backend сохраните вывод платы за адаптером.

`composition.rs`

```rust
use ffcrate::{Node, view};

fn order_row(title: &str, urgent: bool) -> Node {
    view! {
        <Row class="items-center gap-2">
            <Text text={title}/>
            {if urgent { <Text text="Urgent"/> }}
        </Row>
    }
}
```

**Что проверить**

Проверьте углы экрана и работу с минимальным буфером.

## Проверка результата

Соберите целевую плату, замерьте RAM/flash, touch latency и повторное рисование без аппаратного ускорения.

## Что поддерживается в FFCrate

Готового BSP, HAL для плат, планировщика и драйверов дисплея в FFCrate нет.

[Документация FFCrate](/ru/libraries/core/) · [Первоисточник](https://docs.slint.dev/latest/docs/slint/guide/platforms/embedded/)
