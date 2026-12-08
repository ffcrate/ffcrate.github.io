# Svelte-i18n — FFCrate

Библиотека · Частичное покрытие

1 378 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/kaisermann/svelte-i18n)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `init, addMessages, $format` | Locale, Catalog и locale fallback |
| `locale.set, waitLocale, dictionary` | Context и загрузка снимка |

## Как перенести

Перенесите словари сообщений, locale store и fallback в каталог FFCrate. Определите формат подстановок, валюты, даты и язык первого SSR-кадра.

### Регистрация словарей и formatter

Сохраните namespace ключей и fallback. Различные формы числа проверьте по старым fixtures.

`locale.rs`

```rust
#[cfg(feature = "i18n")]
use ffcrate::i18n::Locale;

#[cfg(feature = "i18n")]
fn format_count(preferred: &[&str], fallback: Locale, total: i64) -> String {
    let locale = Locale::choose(preferred.iter().copied(), fallback);
    locale.integer(total)
}
```

**Что проверить**

Откройте страницу на двух языках и проверьте числа.

### Смена локали и async messages

Обновляйте область после готовности словаря. Для SSR передавайте первый locale вместе с данными, чтобы избежать смены подписи при гидратации.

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

Откройте первый HTML на нужном языке и смените локаль с формы.

[Документация к примеру](/ru/libraries/hooks/#api)

## Проверка результата

Проверьте язык при прямом входе по URL и после загрузки Wasm. Добавьте тест RTL, plural и неизвестного ключа.

## Что поддерживается в FFCrate

Для сложных сообщений сначала сопоставьте исходный ICU синтаксис с форматами локального каталога.

[Документация FFCrate](/ru/api/#ffcrate-i18n) · [Первоисточник](https://github.com/kaisermann/svelte-i18n)
