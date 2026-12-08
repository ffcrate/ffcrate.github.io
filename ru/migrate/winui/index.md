# WinUI / Windows App SDK → FFCrate

Перенесите окно или страницу WinUI. Активацию приложения и упаковку Windows оставьте в хосте.

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `WinUI XAML, x:Bind, ItemsRepeater` | Node, view!, функция строки |
| `AppWindow, Window, ExtendsContentIntoTitleBar` | WindowSpec и TitleBar |
| `AutomationPeer, FocusManager` | семантика Node и ElementRef |
| `AppInstance, protocol activation, Package identity` | `DeepLinks, host lifecycle, packaging` |

## Как перенести

Перенесите один экран на тех же входных данных.

### Элементы, x:Bind и DataTemplate

Передайте заголовок и флаг срочности. Обе строки показывают заголовок и добавляют Urgent при включённом флаге.

```xaml
<StackPanel xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
            Orientation="Horizontal" Spacing="8">
  <TextBlock Text="{Binding Title}" />
  <TextBlock Text="Urgent" Visibility="{Binding BadgeVisibility}" />
</StackPanel>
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

### Окна, AppWindow и title bar

Перенесите позицию, режимы, chrome и интерактивные зоны шапки. Сопоставьте доступность кнопок и область перетаскивания.

`desktop.rs`

```rust
use ffcrate::{GlobalId, Node, WindowSpec, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let presented = use_state(|| false);
    let toggle = on_press(|e| presented.update(e, |value| !value));
    let spec = WindowSpec::new("Project inspector", "inspector", 520, 370).custom_chrome(true);

    let window = if *presented.get() {
        view! {
            <Dialog id={GlobalId::new(36)} title={spec.title} on_dismiss={toggle}>
                <Text text={format!("{} × {} · /{}", spec.width, spec.height, spec.route)}/>
            </Dialog>
        }
    } else {
        view! { <Spacer/> }
    };
    view! {
        <Column gap={9.0}>
            <Text text="Secondary window route: inspector" wrap={true}/>
            <Button key={toggle} action={toggle} label="Show window"/>
            {window}
        </Column>
    }
}
```

**Что проверить**

Перетащите окно и проверьте maximize/restore с клавиатуры.

[Документация к примеру](/ru/libraries/desktop/)

### Роли, экшены и фокус

Сохраните роль элемента, имя, доступные действия и фокус. Для встроенной страницы отдельно проверьте переход между её деревом и сценой.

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

Найдите поле через UI Automation и выполните действие фокуса.

[Документация к примеру](/ru/libraries/hooks/#api)

### Жизненный цикл, активация и MSIX

Обработайте активацию открытого и закрытого экземпляров. Зарегистрируйте протокол в выбранном способе поставки и проверьте версию пакета.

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

Откройте одну ссылку при обоих состояниях процесса, затем проверьте обновление.

8 662 звёзд GitHub · WinUI на 2026-12-04. [Источник показателя](https://github.com/microsoft/microsoft-ui-xaml)

## Сравнение с FFCrate

### Интерфейс и ОС

#### `WinUI / Windows App SDK`

WinUI 3 предоставляет нативные контролы Windows и интеграцию Windows App SDK.

[Документация](https://learn.microsoft.com/en-us/windows/apps/winui/winui3/)

#### FFCrate

FFCrate реализует общее Rust-дерево для macOS, Windows, iOS, Android и Web. Windows-хост подключает окно, MSIX, активацию и UI Automation к сцене.

[Документация FFCrate](/ru/libraries/desktop/)

### Поставка и внешняя активация

#### `WinUI / Windows App SDK`

Windows App SDK предоставляет механизмы активации и связывает их с идентичностью пакета.

[Документация](https://learn.microsoft.com/en-us/windows/apps/develop/windows-integration/integrate-sharesheet-receive)

#### FFCrate

FFCrate позволяет из одной модели выполнять команды окна, получать deep link и принимать данные Share Target. Системные параметры остаются в Windows-манифесте.

[Документация FFCrate](/ru/api/#ffcrate-share)

## Исходное поведение

Найдите XAML islands, кастомные шаблоны, AppInstance, MSIX activation, WindowId и контролы, доступные через UIA.

## Перенос представления

Перенесите окно и базовые команды в Application/Scene. Для существующих нативных поверхностей проверьте Embedded и передачу событий от владельца HWND.

## Данные и хост

Сохраните идентичность пакета и формат данных. Перенесите активации и Share Target вместе с манифестом и семантическими ролями дерева FFCrate.

## Сравнение двух версий

Прогоните обновление MSIX, открытие из Share Sheet, фокус Narrator, разные DPI и запуск второго экземпляра.

[Документация](https://learn.microsoft.com/en-us/windows/apps/winui/)

## Библиотеки и инструменты

- [SQLite](/ru/migrate/winui/sqlite/index.md)
- [sqlite-net-pcl](/ru/migrate/winui/sqlite-net/index.md)
- [CommunityToolkit.Mvvm / Мауи](/ru/migrate/winui/community-toolkit/index.md)
- [Инструментарий сообщества Windows](/ru/migrate/winui/winui-community-toolkit/index.md)
- [Microsoft Edge WebView2](/ru/migrate/winui/webview2/index.md)
