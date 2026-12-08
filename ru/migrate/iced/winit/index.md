# Винит FFCrate

Библиотека · Нужен адаптер

6 317 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/rust-windowing/winit)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `ApplicationHandler, WindowAttributes` | Application, WindowSpec, команды |
| `WindowEvent, ScaleFactorChanged, RedrawRequested` | События, ViewportSnapshot, запрос на обновление |

## Как перенести

Выпишите события WindowEvent, event loop и системные типы окон. Переведите viewport, pointer, keys и lifecycle в Application/Scene. Для дополнительного хоста можно реализовать Canvas и передачу событий.

### Event loop и атрибуты окна

Установите единственного владельца цикла и переведите окна по именам и режимам. Если winit сохраняется, встройте сцену через границу хоста.

`desktop.rs`

```rust
use ffcrate::{GlobalId, Node, WindowSpec, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let presented = use_state(|| false);
    let toggle = on_press(|e| presented.update(e, |value| !value));
    let spec = WindowSpec::new("Project inspector", "inspector", 520, 370).custom_chrome(true);

    let window = if *presented.get() {
        view! {
            <Dialog id={GlobalId::new(36)} title={spec.title} on_dismiss={toggle}>
                <Text text={format!("{} × {} · /{}", spec.width, spec.height, spec.route)}/>
            </Dialog>
        }
    } else {
        view! { <Spacer/> }
    };
    view! {
        <Column gap={9.0}>
            <Text text="Secondary window route: inspector" wrap={true}/>
            <Button key={toggle} action={toggle} label="Show window"/>
            {window}
        </Column>
    }
}
```

**Что проверить**

Создайте два окна и закройте одно, не завершая второе.

[Документация к примеру](/ru/libraries/desktop/)

### События, scale factor и focus

Свяжите resize, DPI и ориентацию с одним снимком. Redraw запрашивайте после изменения модели или хостовой геометрии.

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

Перенесите окно на другой экран и проверьте текст и hit testing.

[Документация к примеру](/ru/libraries/hooks/#api)

## Проверка результата

Проверьте close/suspend/resume, DPI, clipboard, ввод IME и курсор на каждой ОС.

## Что поддерживается в FFCrate

Собственные хосты FFCrate имеют более узкую матрицу платформ.

[Документация FFCrate](/ru/libraries/desktop/) · [Первоисточник](https://docs.rs/winit/latest/winit/)
