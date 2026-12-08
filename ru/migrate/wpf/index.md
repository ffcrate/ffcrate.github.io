# WPF → FFCrate

Перенесите одно XAML-представление и сравните привязки, команды и валидацию.

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `UserControl, DataTemplate, ItemsControl` | Node, view!, функция строки |
| `DataContext, ICommand, INotifyPropertyChanged` | `Scene::update, StoreSignal, Context` |
| `ResourceDictionary, Grid, Adorner` | `View, grid, ColorRole, Layer` |
| `Window, Dispatcher, AutomationPeer` | WindowSpec, события и семантика Node |

## Как перенести

Перенесите один экран на тех же входных данных.

### XAML и DataTemplate

Передайте один короткий список записей с id и title. Если API принимает ключ, используйте ID записи.

```xaml
<ItemsControl xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
              ItemsSource="{Binding Orders}">
  <ItemsControl.ItemTemplate>
    <DataTemplate><TextBlock Text="{Binding Title}"/></DataTemplate>
  </ItemsControl.ItemTemplate>
</ItemsControl>
```

`order_rows.rs`

```rust
use ffcrate::{Node, view};

fn orders(rows: &[(u64, &str)]) -> Node {
    let rows = rows
        .iter()
        .map(|&(id, title)| view! { <Text key={id} text={title}/> });
    view! { <View>{rows}</View> }
}
```

**Что проверить**

Переставьте две записи с одним заголовком и проверьте, что их ключи остаются разными.

### Binding, ICommand и ViewModel

Выделите значения ViewModel в модель, CanExecute — в вычисление доступности, а PropertyChanged — в подписку.

`reducer.rs`

```rust
use ffcrate::{Action, ActionKind, Model, Node, Scene, View, WindowCommand, view};

const ADD: u64 = 10;
const RESET: u64 = 11;
struct Counter;

impl Scene for Counter {
    fn view(&self, model: &Model, _: &View) -> Node {
        let count = model.get("count").parse::<u32>().unwrap_or_default();
        view! {
            <View class="p-6 gap-4 bg-canvas">
                <Text class="text-2xl text-primary" text={format!("Count {count}")} />
                <Button action={ADD} label="Add" />
                <Button action={RESET} label="Reset" />
            </View>
        }
    }

    fn update(&self, model: &mut Model, action: &Action, _: &mut Vec<WindowCommand>) {
        let current = model.get("count").parse::<u32>().unwrap_or_default();
        let next = match (action.kind, action.id) {
            (ActionKind::Press, ADD) => current.saturating_add(1),
            (ActionKind::Press, RESET) => 0,
            _ => return,
        };
        model.set("count", next.to_string());
    }
}
```

**Что проверить**

Для одинаковой модели проверяйте визуальное enabled и действие равным правилом.

### Ресурсы, сетка и adorners

Перенесите ресурсы в токены и правила раскладки. Adorner, который измеряется относительно элемента, выразите позиционированным слоем.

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

Проверьте две темы, DPI и видимость слоя над рамкой.

[Документация к примеру](/ru/libraries/layout/)

### Окна, Dispatcher и UI Automation

Окна и команды отправляйте через предусмотренный хост. Отдельно сверяйте роли и фокус с Windows UI Automation.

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

Тестируйте холодный запуск, modal owner, Tab и чтение подписи.

[Документация к примеру](/ru/libraries/desktop/)

7 773 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/dotnet/wpf)

## Сравнение с FFCrate

### Модель и интерфейс

#### `WPF`

WPF связывает XAML-шаблоны с командами и binding на Windows.

[Документация](https://learn.microsoft.com/en-us/dotnet/desktop/wpf/overview/)

#### FFCrate

FFCrate описывает состояние и действия в Rust, затем использует общее дерево для Windows и других хостов. У сцены можно проверить реакцию на команды в Testkit.

[Документация FFCrate](/ru/libraries/core/)

### Окна и документы

#### `WPF`

WPF интегрирует нативное окно, печать и desktop-взаимодействия Windows.

[Документация](https://learn.microsoft.com/en-us/dotnet/desktop/wpf/windows/)

#### FFCrate

FFCrate добавляет собственные команды окна, title bar и контроль событий. Общий экран может использовать системные документы, печать и входящий Share Target через пакеты FFCrate.

[Документация FFCrate](/ru/libraries/desktop/)

## Исходное поведение

Снимите IDataErrorInfo, ICommand, ObservableCollection, virtualizing panels, Dispatcher и кастомный UI Automation provider.

## Перенос представления

Переведите ControlTemplate в функции Node, таблицу в ffcrate-table со стабильными ID, commands в Action. Окно с HWND оставьте старому хосту, пока не проверите порт.

## Данные и хост

Переиспользуйте доменный HTTP/IPC контракт. Сопоставьте подписки ViewModel с моделью сцены. Библиотеки межпроцессного обмена подключаются на стороне приложения.

## Сравнение двух версий

Проверьте UI Automation, DPI нескольких экранов, tab order, ввод локализованного числа и сортировку больших таблиц.

[Документация](https://learn.microsoft.com/en-us/dotnet/desktop/wpf/overview/)

## Библиотеки и инструменты

- [SQLite](/ru/migrate/wpf/sqlite/index.md)
- [MahApps.Metro](/ru/migrate/wpf/mahapps/index.md)
- [WinUI / Windows App SDK](/ru/migrate/wpf/winui/index.md)
- [SkiaSharp](/ru/migrate/wpf/skia-sharp/index.md)
- [sqlite-net-pcl](/ru/migrate/wpf/sqlite-net/index.md)
- [CommunityToolkit.Mvvm / Мауи](/ru/migrate/wpf/community-toolkit/index.md)
- [Microsoft Edge WebView2](/ru/migrate/wpf/webview2/index.md)
