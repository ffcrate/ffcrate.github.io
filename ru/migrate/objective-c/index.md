# Объектив C → FFCrate

Перенесите интерфейс одного контроллера UIKit. Обратные вызовы жизненного цикла оставьте у нативного хоста.

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `UIView, NSView, IBOutlet` | Node, Scene, идентификаторы действий |
| `delegate, target/action, KVO` | `Action, Host adapter, StoreSignal` |
| `NSLayoutConstraint, intrinsicContentSize` | View, свойства размещения, viewport |
| `UIViewController, NSViewController, NSObject` | Embedded, команды окна, типизированный payload |
| `NSManagedObjectContext, NSUserDefaults` | ffcrate-db или Store, версионированный импорт |

## Как перенести

Перенесите один экран на тех же входных данных.

### Иерархия окон, view и controls

Передайте заголовок и флаг срочности. Обе строки показывают заголовок и добавляют Urgent при включённом флаге.

```objective-c
#import <UIKit/UIKit.h>

static UIView *OrderRow(NSString *title, BOOL urgent) {
    UILabel *label = [UILabel new];
    label.text = title;
    UIStackView *row = [[UIStackView alloc] initWithArrangedSubviews:@[label]];
    if (urgent) {
        UILabel *badge = [UILabel new];
        badge.text = @"Urgent";
        [row addArrangedSubview:badge];
    }
    return row;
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

### Делегаты, KVO и вызовы хоста

Известные target/action отобразите на события сцены, внешний KVO — на ревизию и чистый снимок. Удалите наблюдение при отсоединении.

`use_sync_external_store.rs`

```rust
use ffcrate::{
    Node, component,
    hooks::{Scope, StoreSignal},
    view,
};
use std::cell::{Cell, RefCell};

thread_local! {
    static REVISION: Cell<u32> = const { Cell::new(0) };
    static LISTENER: RefCell<Option<StoreSignal>> = const { RefCell::new(None) };
}

// A single subscription for this example. Use a listener map for multiple mounts.
#[component]
fn status(cx: &mut Scope<'_>) -> Node {
    let revision = use_sync_external_store(
        (),
        |signal| {
            LISTENER.with_borrow_mut(|listener| *listener = Some(signal));
            Box::new(|| LISTENER.with_borrow_mut(|listener| *listener = None))
        },
        || REVISION.get(),
        || 0,
    );
    let refresh = on_press(|_| {
        REVISION.set(REVISION.get().saturating_add(1));
        LISTENER.with_borrow(|listener| {
            if let Some(signal) = listener {
                signal.notify();
            }
        });
    });
    view! { <Button action={refresh} label={format!("Revision {revision}")} /> }
}
```

**Что проверить**

Пересоздайте контейнер дважды и проверьте одно обновление на уведомление.

[Документация к примеру](/ru/libraries/hooks/#api)

### Auto Layout и точки измерения

Снимите набор ограничений на нескольких размерах окна. Выразите основную ось, минимальный размер и правило переполнения.

`layout.rs`

```rust
use ffcrate::{ColorRole, Node, Track, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let wide = use_state(|| true);
    let toggle = on_press(|e| wide.update(e, |value| !value));
    let columns = if *wide.get() {
        vec![Track::Pixels(108.0), Track::Fr(1.0)]
    } else {
        vec![Track::Fr(1.0)]
    };

    view! {
        <Column gap={12.0}>
            <Grid columns={columns} gap={8.0}>

                <Text text="Project Atlas" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Design" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Project Nova" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Research" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
            </Grid>
            <Button key={toggle} action={toggle} label="Change column count"/>
        </Column>
    }
}
```

**Что проверить**

Проверьте две локали, длинную подпись и изменённый масштаб.

[Документация к примеру](/ru/libraries/layout/)

### Встраивание, делегаты и нативные данные

Сохраните ObjC-контейнер над внедрённой сценой. Зафиксируйте владение указателями и перевод данных на границе; команды допускайте по известному набору.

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

Отправьте корректный и неизвестный callback, проверьте закрытие владельца.

### NSManagedObject и файловый экспорт

Декодируйте старый тип на стороне ObjC и подготовьте нейтральный экспорт значений и версий. Затем только публикуйте новый формат.

`versioned_import.rs`

```rust
use std::collections::BTreeMap;

#[derive(Default, Debug, PartialEq, Eq)]
struct Preferences {
    compact: bool,
    limit: u32,
}

fn read_export(fields: &BTreeMap<String, String>) -> Result<Preferences, &'static str> {
    if fields.get("version").map(String::as_str) != Some("1") {
        return Err("unsupported export version");
    }
    Ok(Preferences {
        compact: fields
            .get("compact")
            .ok_or("missing compact")?
            .parse()
            .map_err(|_| "invalid compact flag")?,
        limit: fields
            .get("limit")
            .ok_or("missing limit")?
            .parse()
            .map_err(|_| "invalid page limit")?,
    })
}
```

**Что проверить**

Проверьте незнакомую версию, отсутствующий ключ и повторный импорт после сбоя.

## Сравнение с FFCrate

### Сцена внутри приложения

#### `Objective-C`

UIKit и AppKit владеют нативными окнами, представлениями и делегатами.

[Документация](https://developer.apple.com/documentation/uikit)

#### FFCrate

Embedded позволяет разместить Rust-сцену на поверхности, управляемой существующим приложением. Делегат продолжает владеть окном, а события внутри сцены типизированы.

[Документация FFCrate](/ru/api/#ffcrate-brownfield)

### Данные и системные API

#### `Objective-C`

Объекты Objective-C передают результаты через delegates и completion blocks.

[Документация](https://developer.apple.com/documentation/foundation/urlsession)

#### FFCrate

FFCrate может оставить нативному слою системные запросы и передавать в общую модель готовые значения. Тот же доменный код используется и в других хостах.

[Документация FFCrate](/ru/api/#ffcrate-system)

## Исходное поведение

Найдите владельцев UIViewController/NSWindow, ARC-баланс, делегаты, selector/KVO-цепочки и фоновые completion blocks.

## Перенос представления

Оставьте навигацию хоста на пилоте и подключите Embedded к управляемой поверхности после проверки FFI. Делегаты нажимаемых элементов представьте как Action, экран — как Scene.

## Данные и хост

Преобразуйте NSString/NSData в UTF-8 и буферы с явным временем жизни. Любые callbacks из фоновых NSURLSession и Core Data возвращайте очереди-владельцу.

## Сравнение двух версий

Проверьте NSNotification после закрытия, перехват системного ввода, VoiceOver, повторное создание контроллера и отсутствие утечек bridging.

[Документация](https://developer.apple.com/documentation/uikit)

## Библиотеки и инструменты

- [Аламофайр](/ru/migrate/objective-c/alamofire/index.md)
- [AFNetworking](/ru/migrate/objective-c/afnetworking/index.md)
- [SDWebImage](/ru/migrate/objective-c/sdwebimage/index.md)
- [AppKit](/ru/migrate/objective-c/appkit/index.md)
- [AVFoundation](/ru/migrate/objective-c/avfoundation/index.md)
- [Основные данные](/ru/migrate/objective-c/core-data/index.md)
- [Metal](/ru/migrate/objective-c/metal/index.md)
- [UIKit](/ru/migrate/objective-c/uikit/index.md)
- [URLSession](/ru/migrate/objective-c/urlsession/index.md)
