# Авалония FFCrate

Перенесите XAML-привязки и стили ресурсов экрана, затем проверьте его на каждой настольной платформе.

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `.axaml, DataTemplate, UserControl` | Node, view!, функция сборки |
| `ReactiveCommand, WhenAnyValue` | `use_effect, State, StoreSignal` |
| `Styles, :pointerover, Grid` | View, classes!, роли цвета |
| `ApplicationLifetime, TopLevel` | WindowSpec, платформенные адаптеры |

## Как перенести

Перенесите один экран на тех же входных данных.

### AXAML, шаблоны и Controls

Передайте один короткий список записей с id и title. Если API принимает ключ, используйте ID записи.

```xaml
<ItemsControl xmlns="https://github.com/avaloniaui" ItemsSource="{Binding Orders}">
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

### ReactiveUI и команды

Определите наблюдаемый снимок, eligibility команды и момент очистки. Проталкивайте обновление только после изменения источника.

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

Проверьте две подписки и освобождение одной при уходе.

[Документация к примеру](/ru/libraries/hooks/#api)

### Стили, псевдоклассы и отступы

Замените селекторы явными вариантами и классами. Для цветов используйте семантические роли, чтобы сохранить темы.

`theme.rs`

```rust
use ffcrate::{ColorRole, Node, Theme, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let dark = use_state(|| false);
    let toggle = on_press(|e| dark.update(e, |value| !value));
    let theme = if *dark.get() {
        Theme::Dark
    } else {
        Theme::Light
    };

    view! {
        <Column theme={theme} padding={15.0} gap={9.0} radius={10.0}
                background_role={ColorRole::Surface}>
            <Text text="Project ready" color_role={ColorRole::Positive}/>
            <Button key={toggle} action={toggle} label="Switch panel theme"/>
        </Column>
    }
}
```

**Что проверить**

Проверьте hover, фокус и системную смену светлой темы.

[Документация к примеру](/ru/libraries/theme/)

### Оконные хосты и платформенная матрица

Разложите запуск по валидным хостам FFCrate. До переключения проверьте системные функции, DPI и поддержку доступности на целевой ОС.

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

Проверьте закрытие дочернего окна и оставшийся активный главный экземпляр.

[Документация к примеру](/ru/libraries/desktop/)

31 912 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/AvaloniaUI/Avalonia)

## Сравнение с FFCrate

### Разметка на разных хостах

#### `Avalonia`

Avalonia использует XAML, привязки и шаблоны для кроссплатформенного UI.

[Документация](https://docs.avaloniaui.net/)

#### FFCrate

FFCrate описывает представление Rust-функциями и макросом view!, разделяя модель и хост. Веб-хост выводит семантические элементы DOM для тех же Node.

[Документация FFCrate](/ru/libraries/core/)

### Состояние при открытии и перемещении

#### `Avalonia`

Avalonia связывает состояние экрана и дочерних представлений через шаблоны и свойства.

[Документация](https://docs.avaloniaui.net/docs/basics/data/data-binding/)

#### FFCrate

Во FFCrate можно хранить состояние по экземпляру маршрута, а отдельный редактор с GlobalId перемещать между слоем и inline-разметкой.

[Документация FFCrate](/ru/components/portal/)

## Исходное поведение

Отметьте Styles/TemplatedControl, IDataTemplate, Dispatcher и платформы Linux, macOS, Windows, iOS, Android, Web.

## Перенос представления

Превратите ViewModel в снапшот и действия, ресурсные словари — в токены. Списки/меню переведите в Node. Выберите хост для пилота по фактическим платформам проекта.

## Данные и хост

Границы ReactiveUI и системных сервисов сделайте явными, С# код при необходимости оставьте за протоколом. Согласуйте Skia-расширения и их тестовые эталоны.

## Сравнение двух версий

Сверьте focus traversal и clipboard, ввод текста и UI снимок отдельно на нативном и веб-хостах.

[Документация](https://docs.avaloniaui.net/)

## Библиотеки и инструменты

- [ReactiveUI](/ru/migrate/avalonia/reactiveui/index.md)
- [SkiaSharp](/ru/migrate/avalonia/skia-sharp/index.md)
- [CommunityToolkit.Mvvm / Мауи](/ru/migrate/avalonia/community-toolkit/index.md)
- [FluentAvalonia](/ru/migrate/avalonia/fluentavalonia/index.md)
- [Microsoft Edge WebView2](/ru/migrate/avalonia/webview2/index.md)
- [Wayland/Linux десктоп](/ru/migrate/avalonia/wayland/index.md)
