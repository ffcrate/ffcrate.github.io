# Фильтр по настроению

Передайте выбранное настроение из кнопки в сцену и покажите подходящие миксы.

[Быстрый старт обзор](/ru/guides/start/index.md)

## Проверьте фильтр {#run}

```sh
cargo run --locked --offline -p ffcrate-night-signal -- actions
```

С `Focus` видны Relay at Dusk и Blue Hour, с `Unwind` — Glass Tide. `All` возвращает все три карточки. Большая карточка над каталогом остаётся на месте.

## Один идентификатор действия для кнопок {#dispatch}

`<Pressable>` обрабатывает нажатие, наведение и фокус с клавиатуры. Классы задают форму и эффект нажатия. Свойство `selected` отражает текущий фильтр, а оба цвета берутся из палитры приложения. Назначьте трём кнопкам один идентификатор действия и разные значения `action_item`. Сцена получит `ActionKind::ItemPress` с выбранным значением.

```rust src/artwork.rs
pub(crate) fn chip(key: u64, action: u64, item: u64, name: &str, selected: bool) -> Node {
    let background = if selected { VIOLET } else { PANEL };
    let foreground = if selected { INK } else { PAPER };
    view! {
        <Pressable class="justify-center rounded-full ripple" key={key} action={action}
            action_item={item} accessible_name={name} selected={selected}
            height={36.0} padding_xy={(11.0, 0.0)} background={background}>
            <Text text={name} font_size={13.0} color={foreground} bold={selected} />
        </Pressable>
    }
}
```

## Синхронизируйте список и счётчик {#derived}

Запишите выбранное настроение в модель окна. При построении интерфейса передайте его в `matching_tracks`. Используйте один результат и для карточек, и для счётчика в заголовке.

```rust src/lib.rs
fn mood_key(window: u64) -> String {
    format!("signal:{window}:mood")
}

fn mood(model: &Model, window: u64) -> Option<Mood> {
    match model.get(&mood_key(window)) {
        "focus" => Some(Mood::Focus),
        "unwind" => Some(Mood::Unwind),
        _ => None,
    }
}

fn set_mood(model: &mut Model, action: &Action) {
    let value = match action.item {
        Some(1) => "focus",
        Some(2) => "unwind",
        _ => "",
    };
    model.set(mood_key(action.window), value);
}

fn matching_tracks(mood: Option<Mood>, query: &str) -> impl Iterator<Item = &'static Track> {
    let query = query.trim().to_ascii_lowercase();
    TRACKS.iter().filter(move |track| {
        mood.is_none_or(|value| track.mood == value)
            && (track.title.to_ascii_lowercase().contains(&query)
                || track.artist.to_ascii_lowercase().contains(&query))
    })
}
```

Попробуйте запускать окно с выбранным `Unwind`. Задайте начальное значение в модели либо поменяйте значение по умолчанию в `mood` и отдельно сохраните вариант `All`. При запуске будет видна одна карточка, а `All` по-прежнему покажет три.
