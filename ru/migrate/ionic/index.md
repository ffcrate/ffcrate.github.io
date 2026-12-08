# Ionic / Capacitor — FFCrate

Перенесите страницу Ionic и сопоставьте вызовы плагинов Capacitor с доступными сервисами устройства.

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `ion-button, ion-input, Shadow DOM` | `Button, Field, Actions` |
| `IonRouterOutlet, ion-tabs, IonBackButton` | NavigationStack, file_routes!, модель вкладок |
| `Capacitor plugins, registerPlugin` | Request/Reply, платформенный адаптер |
| `Capacitor webDir, service worker` | FFCrate Web, экспорт и офлайн-кеш |

## Как перенести

Перенесите один экран на тех же входных данных.

### Компоненты Ionic и события

Keep the same supplied draft, valid flag and action handlers. Both views display a labeled field and enable Save only for a valid draft.

```html
<ion-input label="Quantity" labelPlacement="stacked" [value]="draft"
           (ionInput)="onAmountInput($event)"></ion-input>
<ion-button [disabled]="!valid" (click)="save()">Save</ion-button>
```

`quantity_fields.rs`

```rust
use ffcrate::{Node, view};

fn quantity(draft: &str, valid: bool, edit: u64, save: u64) -> Node {
    view! {
        <View>
            <Field action={edit} label="Quantity" value={draft}/>
            <Button action={save} label="Save" enabled={valid}/>
        </View>
    }
}
```

**Что проверить**

Type into Quantity and toggle valid from the parent. Verify field updates and whether Save can be pressed.

### IonRouterOutlet, вкладки и Back

Снимите правила сохранения стека каждой вкладки и аппаратного Back. Внешние URL разбирайте независимо от вкладки.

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

Вернитесь в ранее открытую вкладку и проверьте, что черновик и история сохранились.

[Документация к примеру](/ru/libraries/routing/)

### Capacitor и нативные операции

Сопоставьте методы плагина с целевыми хостами и разрешениями. Свой bridge сохраните как приложение к хосту, если операции нет в ядре.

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

Проверьте запуск на браузере без нативного плагина и на устройстве с ним.

### PWA, web assets и офлайн

Разделите SSR, офлайн-ресурсы и конфигурацию native оболочки. Офлайн-тест должен начинаться с успешной установки нужной версии ресурсов.

`web.rs`

```rust
use ffcrate::{ActionKind, ColorRole, Node, component, hooks::Scope, view, web::Dom};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let title = use_state(|| String::from("Design & review"));
    let change = on(ActionKind::Change, |e| {
        title.set(e, e.action.value.clone())
    });

    let page = view! { <Heading level={2} text={title.get().as_str()}/> };
    let html = Dom::new(&page).html();
    view! {
        <Column gap={10.0}>
            <Field key={change} action={change} label="Heading" value={title.get().as_str()}/>
            {page}
            <Text wrap={true} text={html} color_role={ColorRole::Secondary}/>
        </Column>
    }
}
```

**Что проверить**

Запустите начальную страницу, повторите открытие офлайн и проверьте авторизацию при возврате сети.

[Документация к примеру](/ru/libraries/web/)

52 788 звёзд GitHub · Ionic Framework на 2026-12-04. [Источник показателя](https://github.com/ionic-team/ionic-framework)

## Сравнение с FFCrate

### Интерфейс на мобильных хостах

#### `Ionic / Capacitor`

Ionic использует веб-компоненты и CSS в браузере или гибридном приложении.

[Документация](https://ionicframework.com/docs)

#### FFCrate

FFCrate отдаёт браузеру семантическое DOM-дерево, а нативным хостам — общую Rust-сцену для Canvas, локального ввода и окон.

[Документация FFCrate](/ru/libraries/core/)

### Системные плагины

#### `Ionic / Capacitor`

Capacitor даёт веб-коду доступ к системным API через плагины хоста.

[Документация](https://capacitorjs.com/docs)

#### FFCrate

FFCrate предоставляет типы Rust для разрешений, медиа и событий жизненного цикла. Системы сборки проверяют нужные записи манифеста каждой ОС.

[Документация FFCrate](/ru/api/#ffcrate-system)

## Исходное поведение

Снимите плагины, routing/outlet, safe area, URL схемы и использование CSS Shadow DOM. Отметьте, какие фичи зависят от WebView.

## Перенос представления

Разнесите Ionic элементы на View, поля, порталы и стеки. Оставьте внешний HTML в WebView при необходимости. При сравнении фиксируйте прокрутку вложенных областей и escape/back.

## Данные и хост

Запросы к платформе переведите из JS promises в модуль FFCrate или адаптер, сверив права и типы результатов. Сохраните origin, если мигрируете браузерное состояние.

## Сравнение двух версий

На iOS/Android проверьте клавиатуру, возврат из камеры, Link/Intent и разрешения. На вебе — SSR и видимость формы после очистки кеша.

[Документация](https://ionicframework.com/docs)

## Библиотеки и инструменты

- [Tailwind CSS](/ru/migrate/ionic/tailwind/index.md)
- [Реакционный маршрутизатор](/ru/migrate/ionic/react-router/index.md)
- [конденсатор](/ru/migrate/ionic/capacitor/index.md)
- [@ionic/storage](/ru/migrate/ionic/ionic-storage/index.md)
- [Expo FileSystem](/ru/migrate/ionic/expo-file-system/index.md)
- [Угловой маршрутизатор](/ru/migrate/ionic/angular-router/index.md)
- [Камера Экспо](/ru/migrate/ionic/expo-camera/index.md)
