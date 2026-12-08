# egui_plot → FFCrate

Библиотека · Частичное покрытие

494 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/emilk/egui_plot)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `PlotPoints, Line, Legend` | ffcrate-charts и подготовленные ряды |
| `PlotUi, PlotBounds, allow_zoom` | GestureDetector, параметры графика, Tooltip |

## Как перенести

Переведите series, viewport и zoom в данные ffcrate-charts. Вынесите snap/hover и legend в события, сопоставьте систему координат.

### Серии, оси и подписи

Разведите стабильные ID серии и действующие настройки осей. Передайте числа в график после вычисления и фильтрации доменной модели.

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

Сравните порядок точек, диапазон и поведение разрыва данных.

### Pan, zoom и tooltip

Задайте правила scale/translate и совместимость со скроллом. Формат подписи привяжите к масштабу и локали.

`gesture_detector.rs`

```rust
use ffcrate::{ActionKind, ColorRole, Gesture, Node, component, hooks::Scope, view};

#[component]
fn gesture_detector(cx: &mut Scope<'_>) -> Node {
    let distance = use_state(|| 0_i32);
    let drag = on(ActionKind::PanMove, |e| {
        distance.set(e, e.action.delta.x.round() as i32)
    });
    view! {
        <GestureDetector key={drag} action={drag} gestures={Gesture::PAN} height={98.0}
                         padding={15.0} background_role={ColorRole::AccentSoft} radius={9.0}>
            <Text text={format!("Drag horizontally: {} px", distance.get())}/>
        </GestureDetector>
    }
}
```

**Что проверить**

Проверьте wheel/drag, reset и пустой диапазон.

[Документация к примеру](/ru/components/gesture-detector/)

## Проверка результата

Проверьте значения на границах диапазона, точность подсказки, увеличение, reset, NaN и длинные серии.

## Что поддерживается в FFCrate

Типы графиков и GPU производительность нужно сравнить с точным сценарием пользователя.

[Документация FFCrate](/ru/api/#ffcrate-charts) · [Первоисточник](https://docs.rs/egui_plot/latest/egui_plot/)
