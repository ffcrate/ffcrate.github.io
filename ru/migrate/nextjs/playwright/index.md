# Оригинальное название: FFCrate

Инструмент · Нужен адаптер

101 704 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/microsoft/playwright)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `getByRole, click, expect` | семантика Node, роли и события |
| `test fixtures, page.goto, context.setOffline` | опубликованный web-артефакт и Testkit |

## Как перенести

Оставьте браузерные тесты на границе с web-артефактом. Смените локаторы на роли/подписи FFCrate и повторите тест до/после гидратации. Для нативной сцены используйте FFCrate Testkit и прогоны на устройствах.

### Локаторы и события после гидратации

Оставьте Playwright в dev. Стабильные роли и доступные имена упростят повтор теста после смены дерева.

`button.rs`

```rust
use ffcrate::{Align, ButtonVariant, Node, component, hooks::Scope, view};

#[component]
fn button(cx: &mut Scope<'_>) -> Node {
    let saved = use_state(|| false);
    let save = on_press(|e| saved.set(e, true));
    let label = if *saved.get() {
        "preserved"
    } else {
        "Keeping the report"
    };
    view! {
        <Column align={Align::Center}>
            <Button key={save} action={save} label={label}
                    variant={ButtonVariant::Primary} enabled={!*saved.get()}/>
        </Column>
    }
}
```

**Что проверить**

Найдите кнопку по роли и имени и подтвердите изменение текста.

[Документация к примеру](/ru/components/button/)

### SSR, Back и офлайн

Сохраните E2E для браузерного хоста, нативные сценарии выполняйте Testkit. Сравните HTML до загрузки Wasm и после первого события.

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

Откройте прямой путь и нажмите Back в обычном и установленном офлайн-приложении.

[Документация к примеру](/ru/libraries/web/)

## Проверка результата

Прогоните direct links, Back, SSR, offline, клавиатуру и скриншоты на разных движках.

## Что поддерживается в FFCrate

Playwright уместен как инструмент разработки. Пакеты приложения от него не зависят.

[Документация FFCrate](/ru/guides/web/) · [Первоисточник](https://playwright.dev/docs/intro)
