# Оригинальное название: FFCrate

Инструмент · Нужен адаптер

84 356 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/vitejs/vite)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `import.meta.env, dev server, HMR` | Rust/Wasm build, dev site, конфигурация хоста |
| `base, publicDir, dist` | экспорт FFCrate и пути статических ресурсов |

## Как перенести

Сохраните URL base, alias, variables и стратегию ассетов. Для Rust/Wasm начните с скрипта экспорта FFCrate, а существующий Vite оставьте для JS-части до её вывода.

### Сборка клиента, env и proxy

Перенесите прокси, публичные переменные и точку входа Web отдельно. Rust/Wasm и нативный dev-режим имеют собственные шаги обновления.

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

Запустите локальный маршрут с относительным API и проверенным origin.

[Документация к примеру](/ru/libraries/web/)

### Assets, base и выпуск

Сверьте корень сайта и политику кеширования. Публичные ассеты положите в экспорт или явно передайте сборщику.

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

Откройте глубокий URL, обновите страницу и сравните загрузку шрифта и картинки.

[Документация к примеру](/ru/libraries/pack/)

## Проверка результата

Проверьте build без Vite, URL ресурсов, SSR-подстановку origin и отключение dev-only env keys.

## Что поддерживается в FFCrate

Плагины Vite и JS HMR действуют только на своём дереве.

[Документация FFCrate](/ru/guides/web/) · [Первоисточник](https://vite.dev/guide/)
