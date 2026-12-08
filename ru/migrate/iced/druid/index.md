# Друид / Пит → FFCrate

Фреймворк · Нужен адаптер

9 695 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/linebender/druid)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `Data, Lens, WidgetPod` | Scene, Scope и явные входы |
| `PaintCtx, Env, LifeCycle` | графика, ColorRole и эффект |

## Как перенести

Если проект исторически использует Druid, выделите Data/Lens и Widget lifecycle. Сопоставьте lens с адресным изменением модели, а Piet Painter с Canvas.

### Data, Lens и WidgetPod

Перенесите проекцию Lens как функцию чтения и действие записи. Идентификатор поддерева определите независимо от значения.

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

При обновлении одного поля другая панель сохраняет состояние.

### Piet, Env и жизненный цикл

Тему переведите в роли, операции рисования — в узлы и векторные ресурсы по возможности. Нужный lifecycle снимайте в эффекте и адаптере.

`theme.rs`

```rust
use ffcrate::{ColorRole, Node, Theme, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let dark = use_state(|| false);
    let toggle = on_press(|e| dark.update(e, |value| !value));
    let theme = if *dark.get() {
        Theme::Dark
    } else {
        Theme::Light
    };

    view! {
        <Column theme={theme} padding={15.0} gap={9.0} radius={10.0}
                background_role={ColorRole::Surface}>
            <Text text="Project ready" color_role={ColorRole::Positive}/>
            <Button key={toggle} action={toggle} label="Switch panel theme"/>
        </Column>
    }
}
```

**Что проверить**

Сравните тему, отрисовку и освобождение ресурса.

[Документация к примеру](/ru/libraries/theme/)

## Проверка результата

Проверьте изменение вложенной структуры, фокус, клипы и IME.

## Что поддерживается в FFCrate

Druid и специализированные Piet бэкенды не входят в рантайм.

[Документация FFCrate](/ru/libraries/core/) · [Первоисточник](https://github.com/linebender/druid)
