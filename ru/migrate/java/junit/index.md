# JUnit - FFCrate

Библиотека · Нужен адаптер

7 065 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/junit-team/junit-framework)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `@Test, @ParameterizedTest, @BeforeEach` | `Cargo test, Rust fixtures` |
| `JUnit extensions, UI assertions` | Testkit для сцены, отдельный прогон хоста |

## Как перенести

Перенесите таблицы параметров и fixtures в Rust, на границе прежнего API оставьте контрактные тесты обеих реализаций. Для UI примените Testkit.

### Fixtures, assertions и параметризация

Перенесите входы и ожидания, зафиксируйте состояние в начале каждого теста. Rust cases соберите таблицей значений или отдельными тестами.

`typed_state.rs`

```rust
#[derive(Clone, Debug, Default, PartialEq, Eq)]
struct Orders {
    selected: Option<u64>,
}

enum Message {
    Select(u64),
    Leave,
}

fn reduce(state: &mut Orders, message: Message) {
    state.selected = match message {
        Message::Select(id) => Some(id),
        Message::Leave => None,
    };
}
```

**Что проверить**

Сравните покрытие успешного перехода и отклонения.

### Интеграция и системная граница

Тесты Java-сервиса сохраняйте рядом с сервером. Для FFCrate проверяйте семантику узла и событие, затем подтверждайте ОС.

`button.rs`

```rust
use ffcrate::{Align, ButtonVariant, Node, component, hooks::Scope, view};

#[component]
fn button(cx: &mut Scope<'_>) -> Node {
    let saved = use_state(|| false);
    let save = on_press(|e| saved.set(e, true));
    let label = if *saved.get() {
        "preserved"
    } else {
        "Keeping the report"
    };
    view! {
        <Column align={Align::Center}>
            <Button key={save} action={save} label={label}
                    variant={ButtonVariant::Primary} enabled={!*saved.get()}/>
        </Column>
    }
}
```

**Что проверить**

Сделайте один прогон с реальным фокусом и один без платформенного окна.

[Документация к примеру](/ru/components/button/)

## Проверка результата

Выполните набор old/new с теми же данными, проверьте teardown и изоляцию общего состояния.

## Что поддерживается в FFCrate

JVM test extensions и доступ к JDK используются только в прежних модулях.

[Документация FFCrate](/ru/api/#ffcrate-testkit) · [Первоисточник](https://docs.junit.org/current/user-guide/)
