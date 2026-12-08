# SnapKit — FFCrate

Библиотека · Частичное покрытие

20 345 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/SnapKit/SnapKit)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `makeConstraints, edges, priority` | View, grid, padding, размеры |
| `updateConstraints, remakeConstraints` | снимок размеров, View props |

## Как перенести

Преобразуйте makeConstraints и updateConstraints в разрешение размеров, отступы и распределение места в View. Сохраните разные раскладки для компактного и широкого режима.

### Ограничения и размещение

Сначала выразите основную ось и отступы. Сложные взаимные constraints группы разложите на вложенные контейнеры.

`layout.rs`

```rust
use ffcrate::{ColorRole, Node, Track, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let wide = use_state(|| true);
    let toggle = on_press(|e| wide.update(e, |value| !value));
    let columns = if *wide.get() {
        vec![Track::Pixels(108.0), Track::Fr(1.0)]
    } else {
        vec![Track::Fr(1.0)]
    };

    view! {
        <Column gap={12.0}>
            <Grid columns={columns} gap={8.0}>

                <Text text="Project Atlas" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Design" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Project Nova" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Research" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
            </Grid>
            <Button key={toggle} action={toggle} label="Change column count"/>
        </Column>
    }
}
```

**Что проверить**

Сравните замеры узкой и широкой версии экрана.

[Документация к примеру](/ru/libraries/layout/)

### Динамические constraints и resize

Переключайте раскладку по согласованному снимку окна. Если геометрия анимируется, отдельно настройте длительность перехода.

`use_viewport.rs`

```rust
#[cfg(all(feature = "dimensions", feature = "orientation"))]
fn geometry_status(cx: &mut ffcrate::hooks::Scope<'_>) -> ffcrate::Node {
    let status = match cx.use_viewport() {
        Some(snapshot) => format!(
            "{} px · {:?} · revision {}",
            snapshot.dimensions.content().width(),
            snapshot.orientation.screen,
            snapshot.revision
        ),
        None => "Waiting for window measurement".to_owned(),
    };
    ffcrate::view! { <Text text={status} /> }
}
```

**Что проверить**

Поверните устройство и проверьте, где проходит порог новой раскладки.

[Документация к примеру](/ru/libraries/hooks/#api)

## Проверка результата

Проверьте текст крупного размера, неодинаковые ширины, переход между ориентациями и границы клавиатуры.

## Что поддерживается в FFCrate

Для произвольных ограничений между ветками дерева понадобятся явные вычисления размеров или адаптер нативного представления.

[Документация FFCrate](/ru/libraries/layout/) · [Первоисточник](https://snapkit.github.io/SnapKit/)
