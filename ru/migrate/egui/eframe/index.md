# Эфрейм FFCrate

Библиотека · Нужен адаптер

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `run_native, NativeOptions, eframe::App` | desktop::Application и WindowSpec |
| `Storage, App::save` | версионированный снимок и Store |

## Как перенести

Вынесите eframe::App::update в Scene и структуру домена, CreationContext — в точку сборки хоста. Перенесите настройки окна и ключи persistence отдельно.

### Запуск, окно и event loop

Передайте platform config и свойства окна в OS-хост. Функции, которые eframe прокидывал в update, переносятся в Scene.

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

Откройте и восстановите окно после сворачивания.

[Документация к примеру](/ru/libraries/desktop/)

### Сохранение состояния eframe

Соберите только пользовательские настройки, подготовьте версию экспорта. Пересоздавайте нативные ресурсы при открытии.

`versioned_import.rs`

```rust
use std::collections::BTreeMap;

#[derive(Default, Debug, PartialEq, Eq)]
struct Preferences {
    compact: bool,
    limit: u32,
}

fn read_export(fields: &BTreeMap<String, String>) -> Result<Preferences, &'static str> {
    if fields.get("version").map(String::as_str) != Some("1") {
        return Err("unsupported export version");
    }
    Ok(Preferences {
        compact: fields
            .get("compact")
            .ok_or("missing compact")?
            .parse()
            .map_err(|_| "invalid compact flag")?,
        limit: fields
            .get("limit")
            .ok_or("missing limit")?
            .parse()
            .map_err(|_| "invalid page limit")?,
    })
}
```

**Что проверить**

Откройте сохранение старой версии и восстановите layout.

## Проверка результата

Проверьте redraw on demand, загрузку при старте, сохранение состояния и несколько окон.

## Что поддерживается в FFCrate

Режимы Glow и wgpu eframe не подключаются как бэкенд FFCrate.

[Документация FFCrate](/ru/libraries/desktop/) · [Первоисточник](https://docs.rs/eframe/latest/eframe/)
