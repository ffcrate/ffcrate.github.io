# Исполнитель: FFCrate

Сохраните имена маршрутов и для каждого модуля Expo проверьте нужные возможности и разрешения хоста.

## Примеры переноса

- [Выбор и предпросмотр фото](/ru/migrate/expo/pick-photo/index.md)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `app/[id].tsx, Stack, useLocalSearchParams` | `file_routes!, LayoutMatch, NavigationStack` |
| `View, Text` | `View, Node, Scope` |
| `app.json, plugins, usePermissions` | `BuildProperties, Request::capabilities, PermissionStatus` |
| `CameraView, onBarcodeScanned` | `Camera::open, scan, close` |
| `expo-file-system, expo-sqlite, SecureStore` | `ffcrate-files, ffcrate-db, ffcrate-secrets` |
| `TaskManager, BackgroundTask` | `Worklet, native scheduler` |
| `eas.json build profile, EAS Submit` | `Cargo, BuildProperties, ffcrate-pack` |
| `EAS Update, runtimeVersion` | `ffcrate-ota, signed package` |

## Как перенести

Перенесите один экран на тех же входных данных.

### Файловые маршруты, параметры и layout

Read the matched id from your route table. Both pages format positive decimal IDs in JavaScript's safe integer range.

```tsx
import { useLocalSearchParams } from "expo-router";
import { Text } from "react-native";

export default function OrderPage() {
  const { id } = useLocalSearchParams<{ id: string }>();
  const number = Number(id);
  const valid = /^\+?\d+$/.test(id) && Number.isSafeInteger(number) && number > 0;
  return <Text>{valid ? "Order " + number : "Order not found"}</Text>;
}
```

`positive_order.rs`

```rust
fn positive_order(id: &str) -> ffcrate::Node {
    let title = id
        .parse::<u64>()
        .ok()
        .filter(|n| (1..=9_007_199_254_740_991).contains(n))
        .map_or_else(|| "Order not found".into(), |id| format!("Order {id}"));
    ffcrate::view! { <Text text={title}/> }
}
```

**Что проверить**

Open /orders/42 and an invalid ID. Verify Order 42 and Order not found respectively.

### Перенос одного экрана

Перенесите элементы React Native и состояние экрана. Сохраните путь к экрану, чтобы переключать реализацию по одному экрану за раз.

`composition.rs`

```rust
use ffcrate::{Node, view};

fn order_row(title: &str, urgent: bool) -> Node {
    view! {
        <Row class="items-center gap-2">
            <Text text={title}/>
            {if urgent { <Text text="Urgent"/> }}
        </Row>
    }
}
```

**Что проверить**

Сравните текст, кнопки и доступные действия на Android, iOS и в браузере.

### Разрешения и нативная конфигурация

Выпишите записи манифеста, права и ключи plist, которые добавляет каждый config plugin. Проверьте их при нативной сборке. Показывайте состояние интерфейса по результату запроса разрешения.

`system_capability.rs`

```rust
use ffcrate::system::{Operation, Reply, Request, Status};

fn capabilities(action_id: u64) -> Request {
    Request::capabilities(action_id)
}

fn result(encoded: &str, operation: Operation) -> Result<bool, String> {
    let reply = Reply::decode(encoded).ok_or("Invalid host reply")?;
    if reply.status != Status::Ready {
        return Err(reply
            .message()
            .unwrap_or("Operation unavailable")
            .to_owned());
    }
    Ok(reply.supports(operation))
}
```

**Что проверить**

Проверьте чистую установку, отказ в разрешении и операцию, недоступную на хосте. Повторите запрос и проверьте интерфейс.

### Предпросмотр камеры и сканирование кодов

Закрепите сеанс камеры за экраном и сохраните ключ предпросмотра. Обрабатывайте результаты сканирования как действия экрана и закрывайте сеанс при уходе.

`camera.rs`

```rust
use ffcrate::{
    media::{Barcode, BarcodeFormat, Camera, Facing},
    system::{Reply, Request},
};

fn open_preview() -> Request {
    Camera(101).open(201, Facing::Back)
}

fn scan_once() -> Request {
    Camera(101).scan(202, &[BarcodeFormat::Qr])
}

fn read_scan(reply: &Reply) -> Option<String> {
    Barcode::from_reply(reply)?
        .into_iter()
        .next()
        .map(|code| code.value)
}

fn leave_screen() -> Request {
    Camera(101).close(203)
}
```

**Что проверить**

Отсканируйте QR-код. Покиньте экран до завершения второго сканирования и убедитесь, что приложение освободило камеру.

### Файлы, SQLite и защищённое хранилище

Спланируйте отдельно перенос файлов пользователя, записей SQLite и секретов. Проверьте версии схем и испытайте импорт до переключения приложения на новое хранилище.

`sql.rs`

```rust
#[cfg(feature = "db")]
use ffcrate::db::{
    Connection, Error, Migration,
    query::{Column, Table},
};

#[cfg(feature = "db")]
const ORDERS: Table = Table::new("orders");
#[cfg(feature = "db")]
const ID: Column<i64> = ORDERS.column("id");
#[cfg(feature = "db")]
const TITLE: Column<String> = ORDERS.column("title");

#[cfg(feature = "db")]
fn import_order(db: &mut Connection, id: i64, title: &str) -> Result<(), Error> {
    db.migrate(&[Migration {
        version: 1,
        sql: "CREATE TABLE orders (id INTEGER PRIMARY KEY, title TEXT NOT NULL);",
    }])?;
    let update = ORDERS.update(ID.eq(id), [TITLE.set(title)]);
    let insert = ORDERS.insert([ID.set(id), TITLE.set(title)]);
    db.transaction(|db| {
        if db.apply(&update)? == 0 {
            db.apply(&insert)?;
        }
        Ok(())
    })
}

#[cfg(feature = "db")]
fn lookup(db: &mut Connection, id: i64) -> Result<Option<String>, Error> {
    let order_title = ORDERS.query().filter(ID.eq(id)).select(TITLE);
    Ok(db.fetch(&order_title)?.into_iter().next())
}
```

**Что проверить**

Дважды импортируйте копию данных предыдущего выпуска. Сравните ID записей и убедитесь, что повторный импорт не создал дубликатов.

### Фоновые задачи и приостановка приложения

Используйте `Worklet` для вычислений внутри запущенного приложения. Для работы после приостановки используйте поддерживаемый планировщик ОС или API передачи и сохраняйте состояние задачи.

`worklets.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

// Register the worker implementation under this ID in the host.
const PROGRAM: u64 = 39_202;

#[component]
fn calculate(cx: &mut Scope<'_>) -> Node {
    let status = use_state(|| "Idle".to_owned());
    let worker = use_worklet(PROGRAM);
    let run = on_press(|event| {
        status.set(event, "Running".to_owned());
        worker.spawn(event);
        worker.run(event, "48");
    });
    let cancel = on_press(|event| worker.cancel(event));
    cx.on_worklet(&worker, |event| match event.action.kind {
        ActionKind::WorkletProgress
        | ActionKind::WorkletSucceeded
        | ActionKind::WorkletFailed => status.set(event, event.action.value.clone()),
        ActionKind::WorkletCancelled => status.set(event, "Cancelled".to_owned()),
        _ => {}
    });
    view! {
        <View class="gap-2">
            <Text text={status.get()} />
            <Row class="gap-2">
                <Button action={run} label="Calculate" />
                <Button action={cancel} label="Cancel" />
            </Row>
        </View>
    }
}
```

**Что проверить**

Отмените задачу в активном приложении. На каждой поддерживаемой ОС сверните приложение и проверьте, возобновляется ли операция, которую выполняет система.

[Документация к примеру](/ru/libraries/hooks/#api)

### Профили сборки и установщики

Для каждого профиля задайте платформу, подпись и содержимое пакета. Соберите приложение через Cargo и отдельным шагом упакуйте настольный выпуск или отправьте мобильный в магазин.

`pack.rs`

```rust
use ffcrate::{ColorRole, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let format = use_state(|| 0_usize);
    let change = on_press(|e| format.update(e, |i| (i + 1) % 3));
    let (name, files) = [
        ("Portable", "Application and assets"),
        ("Online", "Installer and mirror URLs"),
        ("Offline", "Installer, index and signed package"),
    ][*format.get()];

    view! {
        <Column gap={8.0}>
            <Text text={name} bold={true}/>
            <Text text={files} wrap={true} color_role={ColorRole::Secondary}/>
            <Button key={change} action={change} label="Next format"/>
        </Column>
    }
}
```

**Что проверить**

Установите офлайн-пакет без сети. Запустите приложение и сравните версию с выбранным выпуском.

[Документация к примеру](/ru/libraries/pack/)

### Каналы обновлений и подпись пакетов

Опубликуйте подписанные пакеты macOS и Windows и укажите приложению зеркала его канала. Исполняемый мобильный код поставляйте через канал распространения платформы.

`ota.rs`

```rust
use ffcrate::{ColorRole, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let checked = use_state(|| false);
    let check = on_press(|e| checked.update(e, |value| !value));
    let mirrors = [
        ("Primary", None),
        ("Mirror 1", Some([1, 3, 0])),
        ("Mirror 2", Some([1, 10, 0])),
    ];
    let installed = [1, 2, 0];
    let result = mirrors
        .iter()
        .filter_map(|(name, version)| version.filter(|v| *v > installed).map(|v| (name, v)))
        .max_by_key(|(_, version)| *version);
    let status = match result {
        Some((mirror, [major, minor, patch])) if *checked.get() => {
            format!("{major}.{minor}.{patch} · {mirror}")
        }
        _ => String::from("Installed 1.2.0"),
    };

    view! {
        <Column gap={8.0}>
            <Text text={status} color_role={ColorRole::Positive}/>
            <Text wrap={true} text="Primary source unavailable · two mirrors"/>
            <Button key={check} action={check} label="Compare versions"/>
        </Column>
    }
}
```

**Что проверить**

Отключите одно зеркало, попробуйте пакет с неверной подписью и прервите установку. Убедитесь, что приложение по-прежнему запускается.

[Документация к примеру](/ru/libraries/ota/)

53 983 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/expo/expo)

## Сравнение с FFCrate

### Маршруты

#### `Expo`

Expo Router строит страницы и навигацию из файлов, поддерживает deep links и общий маршрут для мобильного и веб-хостов.

[Документация](https://docs.expo.dev/router/introduction/)

#### FFCrate

FFCrate связывает файловый маршрут с Rust-типами и хранит состояние в экземпляре экрана. Один route можно открыть в Storybook для разных хостов.

[Документация FFCrate](/ru/libraries/routing/)

### Поставка desktop

#### `Expo`

EAS Build собирает приложения. EAS Update доставляет JavaScript и ресурсы сборкам с совместимой версией рантайма.

[Документация](https://docs.expo.dev/eas-update/introduction/)

#### FFCrate

На macOS и Windows OTA скачивает и проверяет весь подписанный пакет. Для распространения доступны переносимый архив, сетевой и офлайн-установщики.

[Документация FFCrate](/ru/libraries/ota/)

### Модули ОС

#### `Expo`

Модули Expo предоставляют JavaScript API для устройств, разрешений и медиа.

[Документация](https://docs.expo.dev/versions/latest/)

#### FFCrate

FFCrate даёт Rust-методы и типизированные ответы нативных хостов. BuildProperties проверяет записи в манифестах, а Web-цель может выбрать доступные браузерные возможности.

[Документация FFCrate](/ru/api/#ffcrate-build-properties)

## Исходное поведение

Снимите список expo-* модулей, app.config, config plugins, associated domains и EAS-профилей. Отдельно запишите, что реально работает только в development build.

## Перенос представления

Перенесите один Expo Router layout и экран в файловые маршруты, NavigationStack и Scene. При работе рядом старую схему открытия ссылок должен обслуживать текущий хост.

## Данные и хост

Разнесите разрешения и ключи сборки в BuildProperties и платформенные манифесты. Сопоставьте Expo Modules API с типизированным контрактом и системным хостом. Замените EAS-задачи своими CI-шагами.

## Сравнение двух версий

Соберите подписанные тестовые артефакты, проверьте upgrade с существующими данными, deep link после холодного старта и сценарий отказа разрешения.

[Документация](https://docs.expo.dev/versions/latest/)

## Библиотеки и инструменты

- [Реанимированный реанимированный Native Reanimated](/ru/migrate/expo/reanimated/index.md)
- [FlashList](/ru/migrate/expo/flashlist/index.md)
- [React Native Менеджер по управлению](/ru/migrate/expo/gesture-handler/index.md)
- [Expo FileSystem](/ru/migrate/expo/expo-file-system/index.md)
- [Expo SecureStore](/ru/migrate/expo/expo-secure-store/index.md)
- [Expo Router](/ru/migrate/expo/expo-router/index.md)
- [Уведомления Expo](/ru/migrate/expo/expo-notifications/index.md)
- [Обновления Expo / Обновление EAS](/ru/migrate/expo/expo-updates/index.md)
- [Expo Image](/ru/migrate/expo/expo-image/index.md)
- [Камера Экспо](/ru/migrate/expo/expo-camera/index.md)
- [Место проведения Expo](/ru/migrate/expo/expo-location/index.md)
- [Экспо SQLite](/ru/migrate/expo/expo-sqlite/index.md)
- [Экспо менеджер задач / BackgroundTask](/ru/migrate/expo/expo-task-manager/index.md)
- [Экспо Authssion](/ru/migrate/expo/expo-auth-session/index.md)
- [Экспо-печать](/ru/migrate/expo/expo-print/index.md)
- [EAS Build / Submit / Рабочие процессы](/ru/migrate/expo/expo-build/index.md)
- [ЭКСПО Аудио / ЭКСПО Видео](/ru/migrate/expo/expo-av/index.md)
