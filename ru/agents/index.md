# FFCrate 0.9.0

## Разработка с помощью местного агента FFCrate

CLI использует Python 3.9 или более поздней версии и стандартную библиотеку. Нативный мост приложений доступен в отладочных сборках с включенной функцией Cargo `agent`. Сервер MCP использует stdio. Мост приложений слушает на обратной связи и принимает токен сеанса, созданный при запуске приложения CLI. В сборке релиза нет моста агента.

### Начать проект с Storybook

```sh
python3 tools/agent/ffcrate-agent new inventory-app
cd inventory-app
cargo run --locked --offline
cargo run --locked --offline --bin storybook
cargo test --locked --offline
```

Новый проект собирает приложение и Storybook в отдельные исполняемые файлы. У них общие экраны на JSX и состояние на Rust. Используйте короткие формы хуков в `#[component]` по примеру счётчика. Вкладывайте дочерние элементы в `view!` и задавайте фиксированные стили литеральными классами. Если владелец приложения решил обойтись без Storybook, передайте `--no-storybook`. В существующем проекте можно убрать `storybook` из стандартных фич Cargo, чтобы не собирать Storybook по умолчанию.

### Запуск отладочной цели

```sh
cargo build --locked --offline -p ffcrate-gallery --features agent
python3 tools/agent/ffcrate-agent launch macos

FFCRATE_MOBILE_AGENT=1 sh scripts/build-mobile-storybook.sh ios
python3 tools/agent/ffcrate-agent launch ios --device DEVICE --artifact 'target/mobile/ios/debug/FFCrate Storybook.app'

FFCRATE_MOBILE_AGENT=1 sh scripts/build-mobile-storybook.sh android
python3 tools/agent/ffcrate-agent launch android --device emulator-5554 --artifact target/mobile/android/debug/ffcrate-storybook.apk
```

Используйте `launch windows` для исполняемого файла, построенного на Windows с той же функцией. В вашем собственном родном приложении вызовите `Application::agent_from_launcher()` за `#[cfg(all(debug_assertions, feature = "agent"))]` и установите функцию `agent` вашего приложения на `ffcrate/agent`. Мобильный запуск принимает `--app-id` и полностью квалифицированный Android `--activity`. Android запуск нуждается в отладываемом APK, поэтому `adb run-as` может передать токен в приложение.

Для web используйте `FFCRATE_WEB_PROFILE=web-dev FFCRATE_WEB_AGENT=1 sh scripts/build-web-storybook.sh`. Откройте локально обслуживаемый Storybook в отдельном профиле Chromium с портом loopback DevTools, затем запустите `launch web --device PORT --artifact URL`. Адаптер использует Node.js 22 или более поздний. Нативные цели используют семантическое дерево FFCrate и входной конвейер хоста. Веб-адаптер использует DOM Chromium и протокол ввода.

### Подключить и проверить

```sh
python3 tools/agent/ffcrate-agent --session SESSION config codex
python3 tools/agent/ffcrate-agent --session SESSION inspect --details
python3 tools/agent/ffcrate-agent --session SESSION test chat-composer
```

Используйте `config claude`, `config cursor` или `config vscode` для конфигурации JSON. `tools` печатает схемы ввода для CLI и MCP. `sessions` перечисляет сохраненные сеансы. Сервер ведет переговоры о MCP 2026-07-28 и поддерживаемых устаревших версиях рукопожатия.

Используйте семантические селекторы с `role`, `name` или непрозрачной строкой `id`. Нативные кадры используют логические оконные координаты. Веб-инспекция включает в себя элементы ниже порта просмотра с `presented: false`. Веб-нажатие прокручивает к цели и проверяет, какой элемент получит указатель. Инспекция возвращает элементы управления, фокус, измеренный набор клавиатуры, идентификаторы компонентов, вводимые предварительные просмотры крючков, изменения рендеринга, частоты обратного вызова потоков и местоположения источников. `ffcrate_edit_hook` применяет типизированное редактирование через кодек крюков DevTools. `ffcrate_reload` сообщает, был ли применен модуль поэтапной родной сцены. Веб-команда перезагружает документ.

Инспектор и веб-инспектор могут скопировать контекст выбранного компонента, включая его источник, значения крючка, текущий маршрут и недавние обязательства. Для автоматизации используйте `ffcrate_element_context`. `ffcrate_preview` открывает историю из установленного каталога и возвращает изображение и отображаемое дерево после появления заголовка истории.

Выберите **инспектировать** в панели инструментов отладки Web Canvas или **Меню Dev - Open DevTools** в приложении. Выберите закодированный вид или компонент, чтобы попробовать фон, цвет текста, радиус, набивку, зазор, размер шрифта или непрозрачность. Примените в разделе Внешний вид и используйте внешний вид Сброс для восстановления значений с места. Переопределение относится к текущему окну отладки и маршруту, и инспектор применяет его до того, как рендер измеряет дерево.

### Повторяющиеся доказательства

`ffcrate_test` читает сценарий из рабочего пространства. Пример композитора чата открывает историю, проверяет фокусировку и кадры вокруг реальной клавиатуры программного обеспечения, набирает несколько строк, отправляет черновик и захватывает скриншоты и файл Chrome Trace. В отчете фиксируются сбои и артефакты на шаг по `target/ffcrate-agent/artifacts/`. `counter` — более короткий сценарий для нативного или веб. Первоначальный сценарий композитора чата предполагает новый процесс. Повторное повторение против сеанса с существующим идентичным сообщением может произвести неоднозначный селектор.

Используйте `ffcrate_evaluate` в нескольких отчетах о сценариях для групповых сбоев и медианного прошедшего времени по платформе и истории. Передайте отчеты `baseline` для сравнения заданий с различными инструкциями или инструментами агента. Сохраняйте сценарий, цель и начальное состояние одинаковыми на разных забегах. Используйте `ffcrate_trace_summary` для медианы фазового уровня, p95 и максимальной продолжительности, каденции обратного вызова, памяти и счетчиков просмотра. Отчеты сохраняют частичные доказательства, когда сценарий выходит из строя.

Используйте `ffcrate_accessibility` для поиска отсутствующих доступных имен, дублирующихся семантических идентификаторов и недействительной фокусировки. Малые области попадания отмечены для ручного обзора. Проверьте порядок чтения экрана и взаимодействие на целевой ОС при принятии изменения.

### Автор, построить и диагностировать

- `ffcrate_catalog` выполняет поиск по историям, компонентам API, библиотекам и руководствам. `ffcrate_docs` читает Markdown, а `ffcrate_tokens` показывает значения тем, которые использует SDK. Запустите `scripts/build-docs.sh` и сохраните сгенерированный каталог `agents/<version>/` для каждого опубликованного SDK. Используйте `--project PATH` для обнаружения SDK приложения или `--version VERSION --docs PATH` для прикрепления архивного каталога.
- `ffcrate_scaffold` печатает экран, историю или форму JSX. `ffcrate_map_design` считывает локальный документ Figma и переменные данные плюс явные отображения. Он возвращает вид JSX и идентификаторы, требующие ручного отображения.
- `ffcrate_check` возвращает диагностику компилятора и локальный журнал. `ffcrate_migrations` извлекает амортизацию из фактического SDK. `ffcrate_release_dependencies` проверяет заблокированный нормальный и построенный график.
- `ffcrate_build_artifact` сообщает размер и SHA-256 для сборки или подписанного обновления артефакта. `ffcrate_verify` сочетает в себе тесты пакетов, проверки зависимостей, хэши артефакта и доказательства сценария. Как CLI, так и MCP сообщают о сбоях в машиночитаемой форме.
- `ffcrate_crash_report` принимает отчеты Apple `.ips`, родные надгробия Android и Play Vitals `reportText`, локальный экспорт кадров Sentry event JSON и FFCrate. Символизация использует идентификатор сборки и проверенный локальный файл символов. Операции Java/Swift без родных адресов кадров и API-интерфейсов поставщиков остаются за пределами этой команды.
- `ffcrate_skills` обнаруживает рецепты рабочего пространства или считывает явно объявленные записи `[package.metadata.ffcrate]` `skills`.

### Ключи хуков в сгенерированном коде

Используйте короткие формы в примерах для читателей. При редактировании приложения сохраняйте существующие явные ключи. Используйте именованные методы `cx` во вспомогательных функциях без `#[component]` и там, где ключ входит в контракт компонента. Для повторных вызовов в одной области выводите ключи из стабильных ID элементов.

| API | When to use an explicit name |
| --- | --- |
| `use_state` | Preserve a state slot when renaming a binding. The window, component instance, key and value schema determine which saved value is read. |
| `use_memo`, `use_ref`, `use_imperative_ref` | Give repeated calls in one scope distinct cache or reference slots. |
| `use_element_ref` | Keep a target key stable when callers address the same element, or assign a distinct key to each target in a loop. |
| `use_effect`, `use_imperative_handle` | Give each effect or handle publication in a reusable helper its own lifecycle slot. Setup and cleanup match by that slot. The short statements have separate slots per call site. |
| `use_sync_external_store` | Choose one slot per subscription when a helper runs several times in one scope. Pass store identity separately to control when to resubscribe. |
| `on`, `on_press` | Preserve an existing action ID or use the same key intentionally for a control's different event kinds. Render and dispatch must calculate the same ID. |
| `use_worklet` | Preserve a lane ID or choose a recognizable thread name for diagnostics. Keep the host program ID as a separate argument. |
| `use_debug_value` | Give diagnostics distinct inspector labels. The label is display text. |

У `use_derived`, `use_context`, `use_service`, `use_safe_area`, `use_dimensions`, `use_orientation` и `use_viewport` нет аргумента для имени слота. `on_worklet` принимает существующий дескриптор worklet. Короткие и именованные примеры приведены в [hook reference](/ru/libraries/hooks/#api).

### Локальный дизайн и выпуск входов

Передайте ключ компонента Figma или идентификатор экземпляра в качестве ключа в `components`. Для картографического управления нужен идентификатор действия. Используйте `tokens` для отображения переменного идентификатора, имени или ключа к роли FFCrate. Ограничения CLI сообщают, что он не может сделать вывод. Минимальное отображение выглядит так.

```json
{
  "components": {"figma-send-button-key": {"type": "Button", "action": 101, "label": "Send"}},
  "tokens": {"VariableID:31:5": "accent"}
}
```

Архивные файлы символов наряду с выпуском и записью каждого файла SHA-256 с использованием `ffcrate_build_artifact`. В архиве JSON есть `schema: 1` и объект `builds`, на который подается идентификатор сборки аварийных отчетов. Каждая запись поставляет `path`, `sha256` и `format` (`macho`, `elf`, `pe`). Записи Mach-O также могут устанавливать `arch`. Пойнт `path` в файле DSYM DWARF, необрезанное ELF или изображение PE с соответствующими данными отладки. Mach-O использует `xcrun atos`. ELF и PE используют установленную `llvm-symbolizer`. Ряды без соответствующей сборки остаются нерешенными.

```sh
python3 tools/agent/ffcrate-agent call ffcrate_verify --args '{"package":"ffcrate","replays":["target/ffcrate-agent/artifacts/SESSION/runs/RUN/report.json"],"artifacts":["target/release/app"],"output":"ci"}'
```

### Ссылки

Next.js предоставляет документацию, соответствующую версии, а Storybook предоставляет каталог компонентов и ссылку на взаимодействие. [Next.js AI Инструменты](https://nextjs.org/docs/app/guides/ai-agents), [Storybook MCP](https://storybook.js.org/docs/ai/reference/mcp-server).

Slint и Flutter показывают, как отделить быстрый тестовый бэкэнд от тестов интеграции пользовательского интерфейса. Сценарий FFCrate использует запущенное приложение с его системной клавиатурой. [Slint тестирует backend](https://github.com/slint-ui/slint/blob/master/internal/backends/testing/README.md), [Флаттер WidgetTester](https://api.flutter.dev/flutter/flutter_test/WidgetTester-class.html), [Дарт MCP](https://dart.googlesource.com/ai/+/HEAD/pkgs/dart_mcp_server/README.md).

Входные и аварийные адаптеры следуют опубликованным контрактам на передачу данных [Типы узлов Фигма](https://developers.figma.com/docs/rest-api/file-node-types/), [Символика Apple](https://developer.apple.com/documentation/xcode/adding-identifiable-symbol-names-to-a-crash-report), [Файлы отладки Sentry Debug](https://docs.sentry.io/platforms/native/data-management/debug-files/).

Звонки с инструментами и инструментами используют версии MCP-контрактов [Открытие MCP](https://modelcontextprotocol.io/specification/2026-07-28/server/discover), [Версия MCP](https://modelcontextprotocol.io/specification/2026-07-28/basic/versioning).
