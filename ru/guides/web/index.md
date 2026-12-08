# Веб и статический экспорт

Соберите HTML на сервере или при сборке. Подключите сессию в браузере, если страница должна реагировать на ввод.

## HTML, DOM или Canvas {#rendering}

| Цель | API или хост | Что получает пользователь |
| --- | --- | --- |
| HTML с сервера или статический экспорт | `Dom::new` и `Dom::html` | HTML с готовым первым экраном |
| Интерактивное веб-приложение | `Session`, Wasm и адаптер браузера | Обновление DOM, ввод и навигация в браузере |
| Устройство и компонент Preview | `ffcrate-preview` и его адаптер Canvas | Интерактивная сцена с выбранными размерами и безопасными отступами |

Экспорт Night Signal записывает первый экран и обложки на диск. Веб-Storybook подключает сессию Wasm, а в режиме SPA может построить первый экран в пустом корневом элементе. [Экспорт первого экрана в HTML](/ru/guides/ship/web-host/)

## Запуск Web Storybook {#storybook}

Выполните команды в POSIX-совместимой оболочке из репозитория SDK. Они соберут и запустят стандартный релизный экспорт. [Цель WebAssembly в Rust](https://doc.rust-lang.org/rustc/platform-support/wasm32-unknown-unknown.html)

```sh
rustup target add wasm32-unknown-unknown
./scripts/build-web-storybook.sh
./target/release/ffcrate-web-storybook serve target/storybook-web 127.0.0.1:4387
```

Откройте пример Navigation, введите черновик, перейдите к деталям и нажмите «Назад» в браузере. Черновик должен остаться. Откройте вход SPA, чтобы увидеть запуск с отрисовкой на клиенте. Для другого профиля сборки подставьте его пути к бинарнику и результату. [Пример Navigation](http://127.0.0.1:4387/navigation/) · [Вход в режиме SPA](http://127.0.0.1:4387/?render=spa) · [Web модуль](/ru/libraries/web/)

## Rebuild and reload during development {#live-reload}

From the SDK root, start the debug development server.

```sh
cargo run --locked --offline -p ffcrate-web-storybook -- dev 127.0.0.1:0
```

Open the address printed by the server. Port `0` picks a free port, so another worktree can run the same command concurrently. To open Storybook from another device on your network, supply the development machine's LAN address and a port, and open the printed URL on that device.

If your Rust toolchain has no bundled WebAssembly linker, set `CARGO_TARGET_WASM32_UNKNOWN_UNKNOWN_LINKER` to the absolute path of an installed `wasm-ld` before starting the server.

The server watches scene, SDK and asset sources and publishes a complete build after a successful export. The browser reloads its current URL, which starts a new Wasm session. If a build fails, the page keeps the last successful export and shows a notice while the compiler errors stay in the terminal. The development page skips service-worker registration. Use the release export to exercise offline installation.

## Держите первый рендер последовательным {#hydration}

При SSR генерируйте первый HTML из того же маршрута, темы, модели и ключей узлов, которые прочитает браузер при гидратации. Эффекты браузера запускайте после монтирования. Дайте каждому серверному запросу своё состояние. Ответы с частными данными держите вне публичного кеша service worker.

## Проверьте автономное развертывание {#offline}

Разместите приложение по HTTPS по настроенному базовому пути. Для Wasm укажите тип `application/wasm`. Откройте страницу и дождитесь, пока её начнёт обслуживать service worker. Отключите сеть и перезагрузите публичный маршрут. Верните сеть, выложите новую сборку и проверьте загрузку новых ресурсов. У worker ограниченная область действия, поэтому повторите проверку по пути, который используете при публикации. [Область действия service worker](https://web.dev/learn/pwa/service-workers#scope)

## Переехать в родной хозяин {#mobile}

Разрешения, экранную клавиатуру и действия скринридера проверьте в нативном Storybook. Превью телефона помогает с раскладкой и безопасными областями. Системная интеграция работает на устройстве или симуляторе. [Урок о мобильном хосте](/ru/guides/ship/mobile-host/)
