# Storybook → FFCrate

Инструмент · Частичное покрытие

91 873 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/storybookjs/storybook)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `CSF, args, decorators` | сцена, входы истории, fixture |
| `play, viewport, addons` | FFCrate Testkit и Storybook по хостам |

## Как перенести

Перенесите каждую CSF-историю в именованную Scene с предсказуемыми данными и вариантами. Используйте общий каталог для desktop и DOM, допишите платформенные сценарии там, где они нужны.

### Истории и параметры

Замените args типизированными входами, decorators — оболочкой общей сцены. Прежние состояния loading/empty/error выделите как варианты.

`storybook.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};
use ffcrate_gallery_scene::catalog::{Availability, Platform, Story};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let web = use_state(|| true);
    let switch = on_press(|e| web.update(e, |value| !value));
    let host = if *web.get() {
        Platform::Web
    } else {
        Platform::Desktop
    };
    let status = Story::new(
        90,
        "Project",
        "Project",
        "Project status",
        Availability::Shared,
        |_| Vec::new(),
    );
    let windows = Story::new(
        91,
        "Windows",
        "Windows",
        "Window controls",
        Availability::Native,
        |_| Vec::new(),
    );
    let entries = [status, windows]
        .into_iter()
        .filter(|story| story.available(host));
    let label = if *web.get() {
        "Host: Web"
    } else {
        "Host: Desktop"
    };

    let rows: Vec<_> = entries.map(|story| view! { <Text text={story.title} /> }).collect();
    view! {
        <View class="gap-2">
            <Text class="font-bold" text="Stories for the selected host" />
            <View class="gap-2">{rows}</View>
            <Button key={switch} action={switch} label={label}/>
        </View>
    }
}
```

**Что проверить**

Откройте прямую ссылку на состояние ошибки и повторите на нативном хосте.

[Документация к примеру](/ru/libraries/storybook/)

### Взаимодействия, снимки и платформы

Привяжите сценарий к названию узла или роли и фиксированному размеру. Для платформенных примеров задокументируйте поддерживаемый хост.

`preview.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};
use ffcrate_preview::{Device, Orientation};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let landscape = use_state(|| false);
    let rotate = on_press(|e| landscape.update(e, |value| !value));
    let orientation = if *landscape.get() {
        Orientation::Landscape
    } else {
        Orientation::Portrait
    };
    let viewport = Device::Ios.viewport(orientation);
    let work = viewport.content();
    let size = format!("iOS: {} × {} px", viewport.size.width, viewport.size.height);
    let area = format!("Content area: {} × {} px", work.width, work.height);

    view! {
        <Column gap={8.0}>
            <Text text={size} bold={true}/>
            <Text text={area}/>
            <Button key={rotate} action={rotate} label="Change orientation"/>
        </Column>
    }
}
```

**Что проверить**

Проверьте фокус, клики и кадр одной истории на заявленных платформах.

[Документация к примеру](/ru/libraries/preview/)

## Проверка результата

Проверьте URL истории, тему, клавиатуру и доступность. Сравнительный кадр привяжите к хосту и размеру.

## Что поддерживается в FFCrate

Контролы, decorators и addons из JS не загружаются. Возьмите параметры истории и Testkit вместо них.

[Документация FFCrate](/ru/libraries/storybook/) · [Первоисточник](https://storybook.js.org/docs/writing-stories)
