# Исполнитель: FFCrate

Библиотека · Нужно добавить

1 275 звёзд GitHub · Rive native runtime на 2026-12-04. [Источник показателя](https://github.com/rive-app/rive-runtime)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `Rive artboard, triggers, inputs` | enum состояния, Motion, команды |
| `.riv assets, mesh, runtime` | векторные позы или fallback video |

## Как перенести

Снимите список artboards, state machines и inputs. Для простых сцен перенесите контуры, Motion и типизированный граф переходов. Для сложных сохраняйте экспорт в проверяемый формат вместе с контрактом состояния.

### Параметры state machine

Выделите входы переходов и правила ожидания. Для интерактивного ассета подтвердите backend или перенесите простые состояния в Scene.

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

Подайте trigger во время активной анимации и сравните переход.

### Экспорт и запасной ресурс

Базовый визуальный сценарий выразите Motion. Интерактивность сложной композиции сохраняйте за адаптером, статический или видео fallback согласуйте отдельно.

`video.rs`

```rust
#[cfg(feature = "video")]
use ffcrate::{
    system::{Request, Source},
    video::{Control, PlaybackOptions, Player},
};

#[cfg(feature = "video")]
fn play_inline(source: &Source) -> Request {
    Player::new(40).open_inline(41, source, PlaybackOptions::default())
}

#[cfg(feature = "video")]
fn pause() -> Request {
    Player::new(40).control(42, Control::Pause)
}

#[cfg(feature = "video")]
fn close() -> Request {
    Player::new(40).close(43)
}
```

**Что проверить**

Проверяйте визуальный кадр и допустимое поведение офлайн.

## Проверка результата

Проверьте переключение нескольких inputs, предыдущий кадр при отмене и стабильность размера рисунка.

## Что поддерживается в FFCrate

Импорт .riv и Rive editor/runtime integration отсутствуют.

[Документация FFCrate](/ru/libraries/animation/) · [Первоисточник](https://github.com/rive-app/rive-runtime)
