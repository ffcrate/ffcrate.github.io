# Скриншоты из игры Canvas - FFCrate

API и стандарты · Частичное покрытие

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `canvas::Program, Frame, Geometry` | Vector/Canvas и состояние сцены |
| `Cursor, canvas::Cache, Program::update` | GestureDetector, снимок состояния и явное обновление |

## Как перенести

Разберите Program::draw/update, geometry cache и interaction mapping. Геометрию переведите в Vector/Canvas, границы привяжите к конкретному viewport.

### Программа холста и слои

Разделите неизменяемые пути и paint. Для интерактивной графики держите transform в модели.

`icon.rs`

```rust
use crate::ControlIcon;
use ffcrate::{Align, ColorRole, IconSize, Node, hooks::Scope, view};

fn icon(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Row align={Align::Center} gap={8.0}>
            <Icon glyph={ControlIcon::Checkmark} icon_size={IconSize::L} color_role={ColorRole::Positive}/>
            <Text text="Project ready"/>
        </Row>
    }
}
```

**Что проверить**

Сравните координаты узлов при resize и high DPI.

[Документация к примеру](/ru/components/icon/)

### Курсор, cache и invalidation

Уточните систему координат внутри canvas. Инвалидируйте рисунок при изменении данных, а не при каждом перемещении курсора без действия.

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

Проверьте hit test и отмену за пределами canvas.

[Документация к примеру](/ru/components/gesture-detector/)

## Проверка результата

Проверьте drag и zoom вокруг курсора, resize, redraw и очистку кеша.

## Что поддерживается в FFCrate

Свой pipeline Iced и его paint backend остаются несовместимы по API.

[Документация FFCrate](/ru/api/#ffcrate-graphics) · [Первоисточник](https://docs.iced.rs/iced/widget/canvas/index.html)
