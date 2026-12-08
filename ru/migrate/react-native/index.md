# React Native — FFCrate

Перенесите один экран и проверьте навигацию, клавиатуру и сохранённые данные на iOS и Android.

Передайте AI-агенту ссылку [llms.txt](/llms.txt) и укажите репозиторий вашего приложения.

## Примеры переноса

- [Список контактов с секциями](/ru/migrate/react-native/contact-sections/index.md)
- [Форма заметки к заказу](/ru/migrate/react-native/draft-form/index.md)
- [Выбор заявки в виртуальном списке](/ru/migrate/react-native/feed-list/index.md)
- [Загрузка списка фильмов](/ru/migrate/react-native/fetch-movies/index.md)
- [Открытие заказа по deep link](/ru/migrate/react-native/order-deep-link/index.md)
- [Переводчик на лету](/ru/migrate/react-native/pizza-translator/index.md)
- [Архивирование сообщения свайпом](/ru/migrate/react-native/swipe-to-archive/index.md)
- [Совместимость классов Tailwind](/ru/migrate/react-native/tailwind-classes/index.md)
- [Импорт черновиков из AsyncStorage](/ru/migrate/react-native/transfer-drafts/index.md)

## Зафиксируйте поведение исходного экрана {#baseline}

Выберите маршрут или пользовательский сценарий в приложении React Native. Зафиксируйте входные данные, состояния экрана, действия, сохранённые данные и переход «Назад». Используйте один тестовый аккаунт или набор данных для обеих версий.

- Сверьте версию React Native, lock-файл и ревизию FFCrate SDK. Для Expo запишите версию SDK, настройки приложения и плагины конфигурации.
- Выпишите импорты, нативные модули, разрешения и платформенные файлы маршрута. Учтите вызовы из хуков и сервисов.

## Выберите хост для пилота {#comparison}

- **Отдельное приложение.** Соберите маршрут с тестовыми данными. Для сборки откройте [руководство по мобильным хостам](/ru/guides/ship/mobile-host/). Так быстрее всего проверить раскладку, действия и клавиатуру.
- **Внутри существующего приложения.** Используйте [Embedded](/ru/api/#ffcrate-brownfield), если маршруту нужны навигация или сервисы текущего приложения. Хост iOS или Android предоставляет поверхность отрисовки, передаёт события ввода и исполняет команды сцены. Проверьте фокус, ввод и жизненный цикл на обеих ОС, прежде чем открывать новый экран пользователям.

## Соберите список зависимостей через CLI {#plan}

Выполните команду из каталога FFCrate и передайте путь к проекту React Native. Для монорепозитория добавьте `--package apps/mobile` с путём к приложению.

```sh
python3 tools/agent/ffcrate-agent migrate ../orders
```

[утилита переноса](/ru/migrate/tool/) также создаёт пилот на Rust из поддерживаемых JSX-компонентов и локального состояния. Остальную работу запланируйте по записям `manual` в `migration-report.json`.

## От TextInput к Field {#scene}

`Field` объединяет подпись и многострочное поле. `Button` задаёт роль кнопки и сообщает о её недоступности. Откройте [полный пример](/ru/migrate/react-native/draft-form/), чтобы сравнить обе версии и проверить ввод после сохранения.

### React Native {#move-view}

[Посмотреть форму на React Native](/ru/migrate/react-native/draft-form/#react-native)

### FFCrate {#move-input}

```rust react_native_order_note.rs
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn order_note(cx: &mut Scope<'_>) -> Node {
    let draft = use_state(String::new);
    let saved = use_state(String::new);
    let edit = on(ActionKind::Change, |e| draft.set(e, e.action.value.clone()));
    let save = on_press(|e| saved.set(e, draft.get().clone()));
    let can_save = !draft.get().is_empty();
    let status = format!("Saved: {}", saved.get());

    view! {
        <View class="p-4 gap-3 bg-canvas">
            <Field action={edit} label="Note" value={draft.get()} multiline/>
            <Button action={save} label="Save" enabled={can_save}/>
            <Text text={status}/>
        </View>
    }
}
```

## Подберите API для своего маршрута {#replacement-map}

Возьмите подходящий пример и сверьте возможности в карточках пакетов ниже. Для функций, которых пока нет в хосте, сохраните адаптер. Например, для FCM на Android или машин состояний Rive.

## Сохраните маршруты, данные и нативные сервисы {#data}

При обновлении сохраните идентификатор приложения в магазине и совместимую подпись. Проверьте, что подписанная сборка открывает сохранённые данные и сессию. Проверьте действующие deep links и разрешения после холодного старта.

Используйте типизированные запросы к нативным модулям. Отдельно проверьте отказ в доступе и отмену. Если во время выпуска доступны обе версии экрана, обе должны читать сохранённые данные.

## Проверьте сценарий перед переключением {#verification}

Повторите исходный сценарий с теми же данными. Для логики сцены используйте [FFCrate Testkit](/ru/guides/ship/verify/), а поведение ОС проверяйте в нативных сборках. Для каждого примера есть свой список проверок. Если приложение выпущено, установите обновление поверх старой сборки и заново откройте сохранённые данные.

## Документация React Native {#references}

- [Руководство по обновлению React Native](https://reactnative.dev/docs/upgrading) и [Upgrade Helper от сообщества](https://react-native-community.github.io/upgrade-helper/) помогают сверить версию и изменения в шаблонах нативных проектов.
- [Гайд Callstack по обновлению встроенного React Native](https://www.callstack.com/blog/how-to-upgrade-react-native-in-a-brownfield-application) описывает настройки сборки и проверки на каждой платформе.

## Библиотеки и инструменты

- [Запрос TanStack](/ru/migrate/react-native/tanstack-query/index.md)
- [Лотти](/ru/migrate/react-native/lottie/index.md)
- [Реакция на навигацию](/ru/migrate/react-native/react-navigation/index.md)
- [Библиотека для тестирования React](/ru/migrate/react-native/react-testing-library/index.md)
- [react-native-maps](/ru/migrate/react-native/react-native-maps/index.md)
- [Реанимированный реанимированный Native Reanimated](/ru/migrate/react-native/reanimated/index.md)
- [VisionCamera](/ru/migrate/react-native/vision-camera/index.md)
- [Горхомский нижний лист](/ru/migrate/react-native/bottom-sheet/index.md)
- [Оригинальное название: Native Skia](/ru/migrate/react-native/rn-skia/index.md)
- [Реакция нативного MMKV](/ru/migrate/react-native/mmkv/index.md)
- [NativeWind](/ru/migrate/react-native/nativewind/index.md)
- [react-native-svg](/ru/migrate/react-native/react-native-svg/index.md)
- [FlashList](/ru/migrate/react-native/flashlist/index.md)
- [Виртуальный TanStack](/ru/migrate/react-native/tanstack-virtual/index.md)
- [React Native Менеджер по управлению](/ru/migrate/react-native/gesture-handler/index.md)
- [Клавиатура Controller](/ru/migrate/react-native/keyboard-controller/index.md)
- [Нативный рендер HTML](/ru/migrate/react-native/native-html/index.md)
- [react-native-safe-area-context](/ru/migrate/react-native/safe-area/index.md)
- [Священник](/ru/migrate/react-native/sentry/index.md)
- [Рив](/ru/migrate/react-native/rive/index.md)
- [Реагируйте на коренных рабочих](/ru/migrate/react-native/worklets/index.md)
