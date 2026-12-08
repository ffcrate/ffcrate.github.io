# Экспорт первого экрана в HTML

Отрисуйте ту же сцену на Rust в HTML и сравните файл с интерактивной версией в браузере.

[Проверка и обзор судна](/ru/guides/ship/index.md)

## Экспортировать первоначальный взгляд {#export}

```sh
cargo run --locked --offline -p ffcrate-night-signal --no-default-features --features web --bin night-signal-html -- target/night-signal-web
```

Откройте `target/night-signal-web/index.html`. Экспорт включает обложки в `media/` и показывает начальную настольную раскладку. Чтобы попробовать поиск и воспроизведение, откройте этап в браузере. Там сцена на Rust работает в Wasm, а звук играет через Web Audio. [Live Night Signal](/ru/guides/start/playback/#preview)

## Сцена совместного использования {#scene}

`Dom::new` принимает то же дерево узлов, что и нативный хост. В экспортированном HTML уже есть заголовки, подписанные поля, изображения и кнопки. В интерактивном режиме хост вычисляет сцену заново при получении действий.

```rust src/html.rs
let scene = NightSignal::new(Lesson::Playback, "media");
let mut model = Model::default();
let view = View {
    window: 1,
    route: "/".into(),
};
model.publish_viewport(
    view.window,
    ViewportSample::new(
        Dimensions::new(Extent::new(870.0, 670.0), 1.0),
        Orientation::default(),
    ),
);
let document = Dom::new(&scene.view(&model, &view));
```

## Сравните с интерактивной версией {#hydrate}

В интерактивном примере введите `glass` и включите микс. Сцена на Rust обрабатывает запрос и навигацию. Браузер запускает звук в ответ на нажатие.

В интерактивном DOM-приложении используйте одинаковые начальные данные, маршрут и ключи при генерации HTML и гидратации. В веб-Storybook можно посмотреть DOM-хост с заранее отрисованными страницами и service worker. [Веб и статический экспорт](/ru/guides/web/) · [Web Storybook](/playground/)
