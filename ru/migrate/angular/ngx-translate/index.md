# ngx-переводчик FFCrate

Библиотека · Частичное покрытие

4 660 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/ngx-translate/core)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `TranslateService, TranslateLoader` | Locale и Catalog |
| `translate pipe, onLangChange, instant` | Context<Locale> и наблюдаемый снимок |

## Как перенести

Перенесите ключи, языковой fallback и подстановки в каталог FFCrate. Переключение локали привяжите к состоянию приложения.

### JSON каталоги и fallback

Вынесите ключи в проверяемый каталог и сохраните правило fallback. Для загружаемых языков изменяйте активный снимок после получения каталога.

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

Проверьте отсутствующий ключ и неподдерживаемый тег.

### Пайпы и переключение языка

Замените pipe функцией форматирования из контекста. Изменение языка обновляет связанный snapshot и подписи полей.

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

Переключите язык с активной формой и проверьте draft.

[Документация к примеру](/ru/libraries/hooks/#api)

## Проверка результата

Проверьте смену языка во время открытого диалога, отсутствующий ключ и направление RTL.

## Что поддерживается в FFCrate

Загрузчики и обработчики missing translations перенесите как контракт адаптера.

[Документация FFCrate](/ru/api/#ffcrate-i18n) · [Первоисточник](https://ngx-translate.org/)
