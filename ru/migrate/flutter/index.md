# Флаттер FFCrate

Перенесите сценарий с виджетами и сравните раскладку, фокус и состояние маршрута с приложением Flutter.

## Примеры переноса

- [Следующая пара слов](/ru/migrate/flutter/word-pair/index.md)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `StatelessWidget, Widget build, child` | `view!, Node` |
| `BoxConstraints, Flexible, Expanded, GridView` | `View, Basis, flex, grid` |
| `StatefulWidget, setState, initState, dispose` | `Scope, use_state, use_effect` |
| `TextEditingController, FocusNode, Form` | `Field, ElementRef` |
| `ListView.builder, SliverList, ScrollController` | `ScrollView, FlashList, VirtualRows` |
| `Navigator.push, PopScope, go_router` | `NavigationStack, file_routes!, DeepLinks` |
| `FutureBuilder, StreamBuilder` | `Resource, Suspense, StoreSignal` |
| `MethodChannel, Semantics, plugin` | `Request, Reply, AccessibleRole` |

## Как перенести

Перенесите один экран на тех же входных данных.

### Свойства виджетов и дочерние элементы

Передайте заголовок и флаг срочности. Обе строки показывают заголовок и добавляют Urgent при включённом флаге.

```dart
import 'package:flutter/widgets.dart';

class OrderRow extends StatelessWidget {
  const OrderRow({super.key, required this.title, required this.urgent});
  final String title;
  final bool urgent;

  @override
  Widget build(BuildContext context) => Row(
    children: [Text(title), if (urgent) const Text('Urgent')],
  );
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

### Ограничения, flex и grid

Измерьте нужные раскладки во Flutter. Укажите на `View` ограничения, растяжение, сжатие и перенос. Сравните, как помещаются дочерние элементы.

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

Сравните длинную подпись в строке при ширине 320 и 1024 логических пикселя.

[Документация к примеру](/ru/libraries/layout/)

### Состояние компонента и очистка

Храните состояние в именованном слоте через `use_state`. Подписывайтесь в `use_effect` и возвращайте очистку для ресурсов, которые Flutter освобождал в `dispose`.

`use_effect.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn editor(cx: &mut Scope<'_>) -> Node {
    let field = use_element_ref();
    use_effect((), move |commands| {
        field.focus(commands);
        None
    });
    view! { <Input reference={field} placeholder="Draft" /> }
}
```

**Что проверить**

Откройте два экземпляра. Измените один и закройте оба. Убедитесь, что состояния не смешались и обе подписки сняты.

[Документация к примеру](/ru/libraries/hooks/#api)

### Редактирование текста и фокус

Храните черновик отдельно от сохранённого значения модели. Отправляйте полю команды фокуса и выделения через `ElementRef`.

`use_element_ref.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn form(cx: &mut Scope<'_>) -> Node {
    let field = use_element_ref();
    let focus = on_press(|event| {
        field.focus(event.commands);
        field.select_all(event.commands);
    });
    view! {
        <View class="gap-2">
            <Input reference={field} placeholder="Order code" />
            <Button action={focus} label="Select code" />
        </View>
    }
}
```

**Что проверить**

Переведите фокус кнопкой, выделите текст и проверьте команды редактирования хоста.

[Документация к примеру](/ru/libraries/hooks/#api)

### Прокрутка и длинные списки

Выберите контейнер прокрутки и способ измерения высоты строк. Сохраняйте видимую запись при добавлении данных. Переносите нестандартное поведение sliver по отдельным сценариям.

`virtual_rows.rs`

```rust
use ffcrate::{Node, hooks::Scope, view};

fn virtual_rows(_cx: &mut Scope<'_>) -> Node {
    let rows: Vec<_> = (1..=40)
        .map(|i| {
            view! {
                <Row padding={6.0} gap={14.0}>
                    <Text text={format!("Entry {i:02}")}/>
                    <Text text={format!("{} items", 300 + i * 8)}/>
                </Row>
            }
        })
        .collect();
    view! { <VirtualRows key={14} height={161.0} row_height={32.0} overscan={3}>{rows}</VirtualRows> }
}
```

**Что проверить**

Загрузите следующую страницу, уйдите из списка и вернитесь. Проверьте восстановление записи и положения прокрутки.

[Документация к примеру](/ru/components/virtual-rows/)

### Навигация и восстановление состояния

Дайте каждой записи стека своё состояние. Обрабатывайте системный Back, несохранённые черновики и результат закрытого экрана в модели навигации.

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

Откройте один элемент дважды и измените оба черновика. Закройте верхний экран и проверьте черновик первого.

[Документация к примеру](/ru/libraries/routing/)

### Асинхронные результаты и потоки

Явно представьте ожидание запроса, успех и ошибку. Для потока изменений предоставьте текущий снимок и подписку, которую компонент может отменить.

`suspense.rs`

```rust
use ffcrate::{Node, Resource, component, view};

#[component]
fn order(resource: &Resource<Result<String, String>>) -> Node {
    view! {
        <Suspense fallback={<Text>Loading order...</Text>}>
            {order_result(resource.read()?.as_ref())}
        </Suspense>
    }
}

fn order_result(result: &Result<String, String>) -> Node {
    result.as_ref().map_or_else(
        |error| view! { <Text class="text-danger">{error}</Text> },
        |title| view! { <Heading level={1}>{title}</Heading> },
    )
}
```

**Что проверить**

Отрисуйте загрузку, успешный ответ и ошибку. Уйдите с экрана до ответа и проверьте, что он не обновил следующий экран.

### Плагины и доступность

Опишите запросы, ответы и разрешения каждого плагина. Укажите доступные имена, роли и действия на узлах сцены. Проверьте мост хоста на целевом устройстве.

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

Отклоните разрешение и проверьте интерфейс. Найдите и активируйте нужный элемент с помощью скринридера.

181 582 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/flutter/flutter)

## Сравнение с FFCrate

### Экран и вывод

#### `Flutter`

Flutter описывает экран виджетами Dart. Раскладкой и отрисовкой управляют деревья элементов и объектов рендеринга Flutter.

[Документация](https://docs.flutter.dev/resources/architectural-overview)

#### FFCrate

FFCrate строит дерево узлов в Rust. Нативные хосты рисуют его через Canvas. Веб-хост отрисовывает семантический HTML и обновляет DOM из Wasm.

[Документация FFCrate](/ru/libraries/web/)

### Работа с платформой

#### `Flutter`

Flutter плагин передаёт вызовы хосту через платформенные каналы или FFI.

[Документация](https://docs.flutter.dev/platform-integration/platform-channels)

#### FFCrate

FFCrate поставляет платформенные Rust-API для файлов, окна, медиа и системных событий в first-party Cargo-графе. Приложение включает нужные функции сборки.

[Документация FFCrate](/ru/api/)

### Восстановление экрана

#### `Flutter`

Flutter использует ключи и механизмы restoration для хранения UI-состояния.

[Документация](https://docs.flutter.dev/platform-integration/android/restore-state-android)

#### FFCrate

В NavigationStack FFCrate каждой записи принадлежит собственный ключ, черновик, история ввода и позиция прокрутки.

[Документация FFCrate](/ru/components/navigation-stack/)

## Исходное поведение

Выберите экран со StatefulWidget, списком, формой и plugin. Зафиксируйте WidgetKey, restoration ID, Navigator и Platform Channels.

## Перенос представления

Разложите build() в Node, View и Pressable. Оставьте состояние в Scene/ComponentScene. Промерьте constraints, flex, safe area, семантику и фокус на каждом хосте.

## Данные и хост

Извлеките правила из Dart и перенесите входы и результаты в Rust. Согласуйте владельца данных и границы платформенных адаптеров прежде, чем удалять MethodChannel.

## Сравнение двух версий

Сравните первый кадр, скроллинг и текст при увеличенном масштабе шрифта, возврат на экран и восстановление черновика после перезапуска.

[Документация](https://docs.flutter.dev/resources/architectural-overview)

## Библиотеки и инструменты

- [Лотти](/ru/migrate/flutter/lottie/index.md)
- [Дио](/ru/migrate/flutter/dio/index.md)
- [Блок / flutter_bloc](/ru/migrate/flutter/flutter-bloc/index.md)
- [FlutterFire/Firebase (недоступная ссылка)](/ru/migrate/flutter/flutter-firebase/index.md)
- [Риверпад](/ru/migrate/flutter/riverpod/index.md)
- [Разработчик / ChangeNotifier](/ru/migrate/flutter/flutter-provider/index.md)
- [flutter_hooks](/ru/migrate/flutter/flutter-hooks/index.md)
- [дрифт](/ru/migrate/flutter/drift/index.md)
- [замороженный](/ru/migrate/flutter/freezed/index.md)
- [permission_handler](/ru/migrate/flutter/flutter-permission-handler/index.md)
- [Рив](/ru/migrate/flutter/rive/index.md)
- [Flutter_test / Интеграция](/ru/migrate/flutter/flutter-test/index.md)
- [go_router](/ru/migrate/flutter/go-router/index.md)
- [shared_preferences](/ru/migrate/flutter/shared-preferences/index.md)
- [video_player](/ru/migrate/flutter/flutter-video/index.md)
