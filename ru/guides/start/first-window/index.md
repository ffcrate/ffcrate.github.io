# Запустите первое окно

Откройте Night Signal и проследите, как сцена на Rust задаёт содержимое нативного окна.

[Быстрый старт обзор](/ru/guides/start/index.md)

## Запуск примера {#run}

Выполните команду из корня репозитория FFCrate со стабильной версией Rust. Для macOS установите инструменты командной строки Xcode. Для Windows понадобятся комплект Rust для MSVC и инструменты сборки C++. [Установка Rust](https://www.rust-lang.org/tools/install)

```sh
cargo run --locked --offline -p ffcrate-night-signal -- first-window
```

В открывшемся окне рядом с названием Relay at Dusk будет фотография радиотелескопа. Сужайте окно, пока фотография не переместится над названием. Аргумент после `--` выбирает этап курса.

## Как сцена попадает в окно {#entry}

`Application` запускает нативный хост со сценой. `WindowSpec` задаёт начальные размеры и заголовок. Обрабатывая события, хост передаёт в `Scene::view` окно и маршрут, для которых нужно построить интерфейс.

```rust src/main.rs
fn start(lesson: Lesson, path: &str) -> Result<(), String> {
    let scene = NightSignal::new(lesson, path).poll_on_native();
    Application::new(scene)
        .task(POLL_PLAYHEAD, || {
            std::thread::sleep(Duration::from_millis(330));
            Ok(String::new())
        })
        .run(WindowSpec::new("Night Signal", "/", 870, 670))
}
```

## Высота области прокрутки {#tree}

В `artwork.rs` шапка, область прокрутки и плеер расположены в колонке. Область прокрутки занимает оставшуюся высоту благодаря `flex(1.0)`. Когда карточек становится больше, они прокручиваются внутри этой области, а плеер остаётся виден внизу.

```rust src/artwork.rs
pub(crate) fn shell(
    lesson: Lesson,
    route: &str,
    page: Node,
    dock: Option<Node>,
    wide: bool,
) -> Node {
    let bottom = (!wide && lesson >= Lesson::Navigation)
        .then(|| crate::panel::bottom_navigation(route, lesson));
    view! {
        <View class="flex-1" theme={Theme::Dark} background={PAGE}>
            {header(lesson, route, wide)}
            <ScrollView class="flex-1" key={if route == "discover" { 10 } else { 11 }} padding_xy={(16.0, 10.0)}>
                {page}
            </ScrollView>
            <View padding_xy={(if wide { 14.0 } else { 12.0 }, 6.0)} gap={7.0}>
                {dock}
                {bottom}
            </View>
        </View>
    }
}
```

Измените отступ у краёв области прокрутки с `16.0` на `24.0` и запустите пример снова. Карточка отодвинется от краёв с обеих сторон, а шапка останется на месте.

## Создание своего проекта {#own-project}

Генератор создаст отдельное приложение и Storybook, которые используют одну локальную библиотеку интерфейса. Проходить курс можно дальше в примере Night Signal.

```sh
tools/agent/ffcrate-agent new listening-app --directory ../listening-app
cd ../listening-app
cargo run --locked --offline
```

В PowerShell запустите генератор командой `python tools/agent/ffcrate-agent new listening-app --directory ../listening-app`. [Структура проекта](/ru/guides/project-structure/)
