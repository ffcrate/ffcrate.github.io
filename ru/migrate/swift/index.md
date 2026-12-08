# Swift/SwiftUI - FFCrate

Перенесите состояние и привязки одного экрана SwiftUI. Системные сервисы подключите через адаптеры.

## Примеры переноса

- [Фильтр избранных мест](/ru/migrate/swift/favorite-places/index.md)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `View, body, ViewBuilder` | view!, Node, аргументы Rust |
| `@State, @Binding, @Observable` | Scope::use_state, действия и снимки |
| `@Environment, EnvironmentObject` | `Context<T>, Services` |
| `.task(id:), onDisappear, Task` | Worklet, эффект с очисткой, результат |
| `ForEach(id:), List, LazyVStack` | стабильный Node key, FlashList, VirtualRows |
| `NavigationPath, sheet, navigationDestination` | NavigationStack и Dialog/BottomSheet |
| `UIHostingController, NSHostingView, representable` | Embedded и собственный нативный адаптер |
| `@Query, ModelContext, NSManagedObjectContext` | ffcrate-db, SQL, снимок модели |

## Как перенести

Перенесите один экран на тех же входных данных.

### SwiftUI View и ViewBuilder

Передайте заголовок и флаг срочности. Обе строки показывают заголовок и добавляют Urgent при включённом флаге.

```swift
import SwiftUI

struct OrderRow: View {
    let title: String
    let urgent: Bool

    var body: some View {
        HStack {
            Text(title)
            if urgent { Text("Urgent") }
        }
    }
}
```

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

Переключите флаг и проверьте, что ключ самой строки сохраняется.

### State, Binding и Observation

Сделайте владельца изменяемого значения явным. Передайте потомку снимок и действие записи вместо Binding, а крупный наблюдаемый объект — через внешний store.

`use_state.rs`

```rust
use ffcrate::{Node, component, view};

#[component]
fn counter() -> Node {
    let count = use_state(|| 0_u32);
    let add = on_press(|event| {
        count.update(event, |value| value.saturating_add(1));
    });
    view! { <Button action={add} label={format!("Count {}", count.get())} /> }
}
```

**Что проверить**

Два экрана могут менять свой фильтр независимо.

[Документация к примеру](/ru/libraries/hooks/#api)

### Environment и зависимости

Отделите настройки отображения от сервисов приложения. Для вложенного контекста сохраните правило ближайшего провайдера и резервное значение.

`context.rs`

```rust
use ffcrate::{
    Node, component,
    hooks::{Context, Scope},
    view,
};

static WORKSPACE: Context<&'static str> = Context::new("example.workspace", || "Unassigned");

#[component]
fn badge(cx: &mut Scope<'_>) -> Node {
    let workspace = use_context(&WORKSPACE);
    view! { <Text text={*workspace} /> }
}

#[component]
fn page(cx: &mut Scope<'_>) -> Node {
    let personal = use_state(|| false);
    let switch = on_press(|event| personal.update(event, |value| !value));
    let workspace = if *personal.get() { "Personal" } else { "Team" };
    let badge = cx.provide_context(&WORKSPACE, workspace, |cx| cx.child("badge", badge));
    view! {
        <View class="gap-2">
            {badge}
            <Button action={switch} label="Switch workspace" />
        </View>
    }
}
```

**Что проверить**

Сравните внешнего и внутреннего провайдера при переключении смены.

[Документация к примеру](/ru/libraries/hooks/#api)

### Задачи, отмена и MainActor

Сделайте команду с идентификатором входа. Фоновая работа отправляет owned payload. Обработчик сцены применяет только актуальное событие.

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

Уйдите до окончания задачи и повторно откройте экран с другими входами.

[Документация к примеру](/ru/libraries/hooks/#api)

### ForEach, List и идентичность

Заимствуйте ID доменной записи. Для swipe actions и групп отдельно опишите поведение и фокус.

`flash_list.rs`

```rust
use ffcrate::{FlashItem, Node, hooks::Scope, view};

fn flash_list(_cx: &mut Scope<'_>) -> Node {
    let items = (1..=50).map(|i| FlashItem::new(i, format!("Project {i:02}"), "Design"));
    view! { <FlashList key={13} height={160.0} row_height={38.0} overscan={2} items={items}/> }
}
```

**Что проверить**

Переставьте строки, измените Dynamic Type и проверьте прокрутку к исходной записи.

[Документация к примеру](/ru/components/flash-list/)

### NavigationStack и презентация

Сопоставьте значения NavigationPath с записями стека, sheet — с отдельным состоянием слоя. Для декодирования маршрута пользуйтесь проверяемыми параметрами.

`routing.rs`

```rust
use ffcrate::{NavigationStack, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let window = cx.window();
    let open = on_press(|e| {
        NavigationStack::load(e.model, window, "orders", "/orders/").push(e.model, "/orders/42/");
    });
    let back = on_press(|e| {
        NavigationStack::load(e.model, window, "orders", "/orders/").pop(e.model);
    });
    let stack = NavigationStack::load(cx.model(), window, "orders", "/orders/");
    let detail = stack.can_pop();
    let page = stack.current();
    let (action, caption) = if detail {
        (back, "Back to")
    } else {
        (open, "Open Project Atlas")
    };

    stack.render(|screen| {
        let input = if detail {
            view! { <Spacer/> }
        } else {
            view! { <Input key={screen.key(1)} placeholder="List draft"/> }
        };
        view! {
            <Column gap={8.0}>
                <Text text={page.route()}/>{input}
                <Button key={action} action={action} label={caption}/>
            </Column>
        }
    })
}
```

**Что проверить**

Откройте запись и sheet, закройте их в обратном порядке, проверьте восстановление черновика.

[Документация к примеру](/ru/libraries/routing/)

### UIKit, AppKit и хост

Определите, кто отвечает за lifecycle, размер и accessibility. В brownfield обрабатывайте команды сцены в контейнере и явно типизируйте сообщения границы.

`host_command.rs`

```rust
enum Command {
    OpenOrder(u64),
    Cancel,
}

fn decode(name: &str, payload: &str) -> Option<Command> {
    match name {
        "open-order" => Some(Command::OpenOrder(payload.parse().ok()?)),
        "cancel" if payload.is_empty() => Some(Command::Cancel),
        _ => None,
    }
}
```

**Что проверить**

Проверьте вставку, фокус и закрытие встроенного экрана при закрытии окна.

### Данные SwiftData и Core Data

Экспортируйте бизнес-значения и явные ID связей через версионированный формат. Для новой схемы проверяйте миграцию в транзакции.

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

Откройте копию старых данных с отношениями и повторите импорт.

70 664 звёзд GitHub · Swift на 2026-12-04. [Источник показателя](https://github.com/swiftlang/swift)

## Сравнение с FFCrate

### Общий интерфейс для разных ОС

#### `Swift / SwiftUI`

SwiftUI описывает декларативные представления и связывает их с наблюдаемой моделью на платформах Apple.

[Документация](https://developer.apple.com/documentation/swiftui/)

#### FFCrate

FFCrate позволяет переиспользовать Rust-дерево и модель ещё и на Windows, Android и в браузере, сохраняя системные вызовы Apple в платформенном адаптере.

[Документация FFCrate](/ru/libraries/core/)

### Состояние при переходах

#### `Swift / SwiftUI`

SwiftUI привязывает состояние к идентичности представления и предоставляет собственный стек навигации.

[Документация](https://developer.apple.com/documentation/swiftui/navigationstack)

#### FFCrate

В FFCrate состояние каждого посещения маршрута принадлежит отдельной записи стека. Перемещение редактора с GlobalId между слоями сохраняет его экземпляр.

[Документация FFCrate](/ru/libraries/routing/)

## Исходное поведение

Отметьте State, Binding, Observation, Environment, NavigationStack и SwiftData. Запишите, когда Task отменяется, какие команды требуют MainActor и как хранится документ.

## Перенос представления

Опишите экран Node и событиями Scene. Binding представьте как данные и действие. Поставьте контекст или Services::scope на границе вложенного дерева. Держите UIKit/AppKit-обвязку у владельца поверхности.

## Данные и хост

Оставьте SwiftAPI с entitlement и delegate в Xcode-таргете, передавайте через свою границу FFI значения с явным владением. Проверяйте доступность APIs по версии ОС.

## Сравнение двух версий

На iPhone и macOS, если сборка нужна на обеих системах, проверьте VoiceOver, Dynamic Type, клавиатуру, deep link и отмену при закрытии окна.

[Документация](https://developer.apple.com/documentation/swiftui)

## Библиотеки и инструменты

- [Аламофайр](/ru/migrate/swift/alamofire/index.md)
- [SDWebImage](/ru/migrate/swift/sdwebimage/index.md)
- [Кингфишинг](/ru/migrate/swift/kingfisher/index.md)
- [SnapKit](/ru/migrate/swift/snapkit/index.md)
- [Композитная архитектура](/ru/migrate/swift/swift-tca/index.md)
- [Менеджер пакетов Swift](/ru/migrate/swift/swift-package-manager/index.md)
- [AppKit](/ru/migrate/swift/appkit/index.md)
- [AVFoundation](/ru/migrate/swift/avfoundation/index.md)
- [Комбинировать](/ru/migrate/swift/combine/index.md)
- [Основные данные](/ru/migrate/swift/core-data/index.md)
- [Свифт-конкурентность](/ru/migrate/swift/swift-concurrency/index.md)
- [Быстрое наблюдение](/ru/migrate/swift/swift-observation/index.md)
- [SwiftData](/ru/migrate/swift/swiftdata/index.md)
- [UIKit](/ru/migrate/swift/uikit/index.md)
