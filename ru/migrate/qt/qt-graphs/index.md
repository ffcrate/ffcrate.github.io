# Графики Qt → FFCrate

Библиотека · Частичное покрытие

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `GraphsView, LineSeries, ValueAxis` | ffcrate-charts и подготовленные ряды |
| `GraphsView gestures, Q3D scatter` | GestureDetector, 2D chart или GPU адаптер |

## Как перенести

Привяжите series, оси, подписи и пользовательский выбор к типам ffcrate-charts. Вынесите агрегацию точек из дерева компонента.

### Серии, axes и легенда

Перенесите ID серии, подписи и диапазоны из графика в модель. Подготовьте точки до вызова рендера.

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

Сравните диапазон с отрицательной точкой и с пустой серией.

### Выбор, вращение и подсказки

Сохраните selection и pan/zoom отдельными действиями. 3D представление держите за специализированным рендером.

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

Проверьте hit test и отмену движения на краю.

[Документация к примеру](/ru/components/gesture-detector/)

## Проверка результата

Сравните диапазоны, пропуски данных, работу hover и длину серии.

## Что поддерживается в FFCrate

Для трёхмерных графиков и специализированных Qt-шейдеров предусмотрите собственную поверхность.

[Документация FFCrate](/ru/api/#ffcrate-charts) · [Первоисточник](https://doc.qt.io/qt-6/qtgraphs-index.html)
