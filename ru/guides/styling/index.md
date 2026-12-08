# Стили и темы

Задавайте отступы и цвета проверяемыми классами. Размеры и состояние выбора передавайте через свойства на Rust.

## Разберите счётчик {#counter}

Счётчик получает текущее число и идентификатор действия. За отступы и цвета темы отвечают классы. Подставьте подпись и идентификатор в фигурные скобки, чтобы передать значения из Rust. [Попробуйте счётчик](/playground/counter/)

```rust counter.rs
use ffcrate::{Node, view};

fn counter_view(count: u32, increment: u64) -> Node {
    let label = format!("Count {count}");
    view! {
        <View class="p-6 gap-4 bg-canvas">
            <Text class="text-2xl text-primary">{label}</Text>
            <Pressable class="p-3 bg-accent rounded-lg" action={increment}>
                <Text class="text-on-accent">Increment</Text>
            </Pressable>
        </View>
    }
}
```

Пишите обычный текст между тегами `Text` или `Heading`. Подставляйте значение через `<Text>{label}</Text>`. Для эмодзи или типографского многоточия используйте строку Rust в фигурных скобках.

Внутри `View` вставляйте необязательный узел через `{child}`, а список или итератор через `{rows}`. Для условного узла используйте `{if error { <Text>Try again</Text> }}`. Если у интерактивного тега пропущен `key`, ключом становится `action`. Если несколько элементов используют одно действие, задайте каждому отдельный ключ. При совпадении свойств класс уступает явно заданному параметру.

Используйте `sm:` и `md:` для порогов ширины окна. Пометьте родителя `@container` и примените `@sm:` к дочернему элементу, чтобы учитывать ширину родителя. Поддержку классов и различия хостов описывает [карта утилит Tailwind](/ru/migrate/react-native/tailwind-classes/).

## Устройте строку или колонку {#layout}

В широком окне Night Signal раскладывает карточки по трём равным колонкам, а на телефоне ставит обложку и название в одну строку. Задайте зазор у контейнера, чтобы расстояние между дочерними элементами было одинаковым. [Уроки искусства и макета](/ru/guides/start/components/)

```rust src/browse.rs
fn card(app: &NightSignal, track: &Track, wide: bool) -> Node {
    let key = 300 + track.id;
    let art = if wide {
        cover(app, track, 80.0, false)
    } else {
        view! { <Image class="rounded-xl" width={49.0} height={49.0}
        src={app.asset(track, "jpg")} fit={ImageFit::Cover} /> }
    };
    let artist = format!("{} · {}", track.artist, track.mood.label());
    let arrow = (app.lesson >= Lesson::Navigation).then(|| Glyph::Open.paint(SUBTLE));
    let metadata = view! {
        <Row class="items-center gap-1" flex={if wide { 0.0 } else { 1.0 }}>
            <View class="flex-1" gap={3.0}>
                <Text class="font-bold" text={track.title} font_size={15.0} color={PAPER} />
                <Text class="text-xs" text={artist} color={SUBTLE} />
            </View>
            {arrow}
        </Row>
    };
    let direction = if wide {
        Direction::Column
    } else {
        Direction::Row
    };
    let align = if wide { Align::Stretch } else { Align::Center };
    if app.lesson >= Lesson::Navigation {
        view! {
            <Pressable class="p-2 gap-2 justify-center ripple" key={key} action={DETAIL}
                action_item={track.id} accessible_name={format!("Open {}", track.title)}
                direction={direction} align={align} background={TILE} radius={11.0}>
                {art}
                {metadata}
            </Pressable>
        }
    } else {
        view! {
            <View class="p-2 gap-2" key={key} semantic={Semantic::ListItem}
                direction={direction} align={align} background={TILE} radius={11.0}>
                {art}
                {metadata}
            </View>
        }
    }
}
```

Задайте направление, поперечное выравнивание, перенос и базовый размер у `View` через свойства или классы. Если раскладка меняется по ширине, читайте размер области там, где выбираете раскладку. [Вид и планировка](/ru/libraries/layout/) · [Крючки для просмотра](/ru/libraries/hooks/#hook-window) · [Оси CSS Flexbox](https://www.w3.org/TR/css-flexbox-1/#box-model)

## Дайте цветам роль {#theme}

Используйте `ColorRole`, если цвет должен меняться вместе с темой. Назначьте панели и фону страницы отдельные роли, а второстепенному статусу — роль приглушённого текста. Для ряда данных в диаграмме можно задать оттенок, который будет одинаковым в обеих темах. [Темы](/ru/libraries/theme/) · [Palette](/ru/components/palette/)

## Применять вариант {#variants}

Выбирайте стиль активного или отключённого элемента по модели. В Night Signal кнопка текущего настроения меняет заливку и сообщает вспомогательным технологиям, что она выбрана. Если в поле ошибка, покажите её текст рядом с визуальным выделением. [Настраиваемые пресс-формы](/ru/guides/start/actions/)

## Испытание на границах {#check}

Попробуйте длинное название в узком окне. В обеих темах проверьте перенос текста, видимость фокуса и размеры зон нажатия. Во время анимации смените её конечное состояние и повторите тест с системной настройкой уменьшения движения. [анимация](/ru/libraries/animation/)
