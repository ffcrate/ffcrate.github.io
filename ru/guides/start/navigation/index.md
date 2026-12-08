# Откройте микс и вернитесь к результатам поиска

Храните состояние экрана в стеке навигации, а список сохранённых миксов — по их идентификаторам.

[Быстрый старт обзор](/ru/guides/start/index.md)

## Откройте микс и вернитесь назад {#run}

```sh
cargo run --locked --offline -p ffcrate-night-signal -- navigation
```

Введите `glass`, откройте Glass Tide и нажмите `Save`. Нажмите `Back` и проверьте, что запрос остался в поле. Откройте `Saved` из нижних вкладок телефона или из шапки широкого окна. В списке должен быть Glass Tide.

## Постройте маршрут по записи трека {#stack}

Карточка отправляет идентификатор микса. Сцена ищет его в каталоге и добавляет в стек маршрут, например `track/glass`. `NavigationStack::render` строит активный экран. Поле поиска берёт ключ своей области из записи каталога в стеке.

```rust src/lib.rs
fn stack(model: &Model, window: u64) -> NavigationStack {
    NavigationStack::load(model, window, "night-signal", "discover")
}

fn navigate(model: &mut Model, action: &Action, stack: &mut NavigationStack) -> bool {
    match action.id {
        DETAIL => {
            if let Some(track) = action.item.and_then(tracks::by_id) {
                stack.push(model, format!("track/{}", track.slug));
            }
        }
        LIBRARY if stack.current().route() != "saved" => {
            stack.push(model, "saved");
        }
        HOME => {
            stack.pop_to_root(model);
        }
        BACK => {
            stack.pop(model);
        }
        SAVE => {
            if let Some(track) = action.item.and_then(tracks::by_id) {
                let key = saved_key(action.window, track);
                let next = if model.get(&key) == "yes" { "" } else { "yes" };
                model.set(key, next);
            }
        }
        _ => return false,
    }
    true
}
```

## Сохраняйте по идентификатору микса {#instance}

Ключ в стеке относится к одному посещению экрана. В модели окна храните отметку о сохранении по идентификатору микса. При повторном открытии экрана отметка сохранится. Пример держит список в памяти. Чтобы восстановить список при запуске, запишите идентификаторы в файл или базу данных. [Навигация](/ru/libraries/routing/) · [Хранение](/ru/libraries/storage-options/)

## Удалите сохранённый микс {#exercise}

Откройте Glass Tide в `Saved`, удалите его из подборки и вернитесь назад. Список станет пустым. Выберите `Discover` и проверьте, что в поле поиска осталось `glass`.
