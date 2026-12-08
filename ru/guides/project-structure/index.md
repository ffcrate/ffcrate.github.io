# Структура проекта

Начните с одного пакета Rust. Выделяйте общие экраны, предметные правила и точки входа в отдельные пакеты, когда у них появляются разные потребители.

## Когда нужен новый пакет {#where-to-put-repository-boundaries}

Для одного исполняемого файла оставьте точку входа в `src/main.rs`. Каждому экрану дайте свой модуль, например `src/orders/`. Ресурсы храните в `assets/`, интеграционные тесты — в `tests/`.

Если добавляете хост или утилиту со своей точкой входа, выделите пакет в том же Cargo workspace. У пакетов общий `Cargo.lock`. Версии и пути зависимостей задайте в `[workspace.dependencies]`, а нужные features включите у каждого хоста. [Рабочие пространства Cargo](https://doc.rust-lang.org/cargo/reference/workspaces.html)

Храните Storybook, примеры и инструменты рядом с API, которое они используют. Если приложение и SDK выпускаются отдельно, закрепите версию SDK в приложении. Для разработки с локальной копией подключите её через зависимость Cargo `path`.

## Develop in parallel Git worktrees {#worktrees}

Give each worktree its own Cargo target and build directories. Cargo already shares downloaded registry and Git sources through `CARGO_HOME`. The `target` directory holds compiled objects and libraries for your workspace and its dependencies, incremental state, tests, executables and debugging symbols. On macOS, the default `unpacked` debugging format also keeps object files for the debugger. Features, platforms and profiles can produce additional copies. Sharing the compiler output directory can make a build in one worktree reuse stale code from another. [Cargo build cache](https://doc.rust-lang.org/cargo/reference/build-cache.html) · [Cargo debug information](https://doc.rust-lang.org/cargo/reference/profiles.html#split-debuginfo) · [Cargo worktree freshness issue](https://github.com/rust-lang/cargo/issues/12516)

For `ffcrate = { path = "../ffcrate" }`, resolve that sibling in each worktree. From an application checkout with a sibling SDK, run the following in a POSIX shell.

```sh
sdk=$(cd ../ffcrate && pwd -P)
mkdir -p ../feature-a
git worktree add -b feature-a ../feature-a/app
ln -s "$sdk" ../feature-a/ffcrate
cd ../feature-a/app
```

Keep the shared SDK checkout at a fixed revision during app-only work. When a branch changes the SDK, give that branch its own SDK checkout at the sibling path.

Использовать `cargo check` in worktrees where you only need compiler feedback. It writes metadata and builds tools needed at compile time. Build, run and link tests in the worktrees that need executables.

```sh
CARGO_PROFILE_DEV_INCREMENTAL=false cargo check --locked --offline
```

For a worktree that runs an app and needs to save disk space, set these options before the first build and keep them in the launch environment for Fast Refresh.

```sh
export CARGO_PROFILE_DEV_DEBUG=0
export CARGO_PROFILE_DEV_INCREMENTAL=false
cargo build --locked --offline
```

Использовать `CARGO_PROFILE_DEV_DEBUG=line-tables-only` to keep file and line information for backtraces. On macOS, `CARGO_PROFILE_DEV_SPLIT_DEBUGINFO=packed` puts that information in `.dSYM` bundles and can reduce disk use further. Leave incremental compilation enabled in worktrees where faster repeated builds matter more than disk use. Changing these settings creates a new set of build artifacts. [Cargo profiles](https://doc.rust-lang.org/cargo/reference/profiles.html)

Desktop Storybook uses the same Cargo target directory for its host and its local Fast Refresh worker. The default is `target` in its worktree. When you move that directory, pass `CARGO_TARGET_DIR` in the launch environment. Other desktop apps using `Reloadable::new` can opt in with `Watch::target_dir`. When migrating from an older Desktop Storybook, the previous `target/ffcrate-live/build` can be removed after stopping any older instances that use it.

Start with plain Cargo. If the second worktree still spends a lot of time rebuilding dependencies, measure a compiler cache with the same commit, compiler, profile, target and features in two fresh worktrees. On APFS, Kache and mbx can restore matching files as copy-on-write clones when the cache and targets share a volume. Absolute paths and compiler settings can change artifact bytes even when source code matches. [Kache configuration](https://ninja.kunobi.com/docs/kache/getting-started/configuration) · [sccache](https://github.com/mozilla/sccache#usage) · [mbx output restoration](https://mr-boxington.jdx.dev/installation#supported-platforms)

Let each running Storybook use the source checkout that built it. Give web servers different ports and choose a different simulator or emulator for each native mobile worktree. [Web Storybook development server](/ru/guides/web/#live-reload)

## Настольные, мобильные и веб-хосты

В примере три точки входа и одна общая библиотека интерфейса. Генератор также собирает приложение и Storybook в два отдельных бинарника с общей библиотекой.

```text
orders-app/
  Cargo.toml
  Cargo.lock
  README.md
  apps/
    desktop/             # Windows, menus and packaging
    mobile/              # iOS and Android entry points, manifests and permissions
    web/                 # HTTP entry point, SSR, Wasm loading and PWA
  crates/
    orders-ui/
      src/
        lib.rs
        app.rs           # Shared shell and scene composition
        routes.rs        # Route table
        screens/
          orders.rs      # Screen composition and actions
        features/
          order_filter/  # Shared by screens that use the same filter
        shared/
          theme.rs       # Product roles and styling
    orders-domain/       # Order types, validation and rules
    orders-data/         # Data adapters, requests and persistence
  assets/
  docs/
  scripts/
  tests/
```

Объявите `OrderSource` в `orders-domain` и передайте реализацию при запуске. Интерфейс сможет читать заказы через один контракт на каждом хосте. Манифест iOS, Windows Share Target и настройки service worker храните у соответствующего хоста.

```text
desktop / mobile / web ──→ orders-ui   ──┐
                      └──→ orders-data ──┴──→ orders-domain
```

## Куда добавлять код {#where-new-code-belongs}

| Изменения | Местоположение |
| --- | --- |
| Планировка и события для одного экрана | Модуль в `screens/` |
| Валидация или бизнес-правила | Типы предметной области и обычные тесты Rust |
| Сценарий, общий для нескольких экранов | Модуль в `features/` с небольшим публичным API |
| HTTP, SQL, файлы и кэш | Адаптер, который преобразует входные записи в предметные типы |
| Компонент или цветовая роль для нескольких экранов | `shared/ui` или `shared/theme` |
| Настройки ОС и инициализация сервиса | Пакет этого хоста |

Храните файлы одного сценария рядом. Экспортируйте нужные вызывающему коду типы через `pub use`. Если тип нужен двум модулям, разместите его рядом с правилом или данными, которые он описывает. [Feature-Sliced Design](https://feature-sliced.design/docs/reference/slices-segments) · [Видимость Rust](https://doc.rust-lang.org/reference/visibility-and-privacy.html)

## Государство и события

Стройте дерево `Node` из модели в `Scene::view`. В `Scene::update` изменяйте модель или отправляйте `WindowCommand`. Долгий ввод-вывод поручайте сервису или задаче хоста. Между потоками передавайте значения с владением.

Пишите экраны с `ffcrate::view!`. В `#[component]` используйте короткие формы хуков для локального состояния, эффектов и событий. Монтируйте корневой компонент через `ComponentScene`. В существующей сцене используйте `Scope::render` вместе с `Scope::dispatch`. [Состояние и последствия](/ru/guides/hooks/)

Держите черновик поля в состоянии его экрана. Если фильтр должен открываться по общей ссылке, поместите его в URL. Записывайте настройки и черновики в хранилище, когда их нужно восстановить после перезапуска.

Ключ строки берите из идентификатора записи. Каждому экрану в стеке дайте отдельный ключ. При удалении компонента завершайте его подписки. Держите модели окон и области `Services` серверных запросов отдельно друг от друга. [Архитектура сцены](/ru/guides/architecture/) · [Навигация и глубокие связи](/ru/libraries/routing/)

## Проектная документация

В примерах интерфейса сначала показывайте JSX. Используйте короткие формы хуков в первом примере и показывайте именованный вызов там, где нужен явный ключ. Размещайте модели Rust, настройки хоста и команды сборки рядом с шагом, который их использует.

Запишите команды запуска и тестов, версию SDK и точки входа в `README.md`. Архитектурные решения храните в `docs/`.

Опишите результат, который можно воспроизвести. Для `/orders/` проверьте, что при возврате из деталей фильтр сохранился, а новый список открылся без фильтра.

- Ссылки на Markdown, Rust API и Storybook для закреплённой версии SDK ищите в `llms.txt` и каталоге этой версии.
- Проверяйте общую сцену с `ffcrate-testkit`. Системную клавиатуру, запросы разрешений и подпись проверьте на целевом хосте.
- Проверьте зависимости `normal,build` с теми features и целью, с которыми будете выпускать приложение. Трассировку и тестовые данные оставьте в сборке для разработки.

[Развивайте с местным агентом](/ru/agents/) · [Миграция из React](/ru/guides/migrate-react/)
