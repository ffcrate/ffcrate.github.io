# Vue I18n — FFCrate

Библиотека · Частичное покрытие

2 723 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/intlify/vue-i18n)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `createI18n, t, plural, fallbackLocale` | Locale, Catalog и Plural |
| `d(), n(), locale.value, lazy messages` | Locale и снимок настроек |

## Как перенести

Экспортируйте ключи сообщений, понятные значения и правила plural/select. Адаптируйте формат к каталогу ffcrate-i18n, сохраните языковые fallback и форматирование дат.

### Каталоги, fallback и plural

Вынесите ключи в проверяемый каталог. Сопоставьте формы множественного числа и fallback для отсутствующих переводов.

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

Проверьте 0, 1, 2 и 5 и незнакомый locale tag.

### Форматы и динамическая локаль

Дата и число форматируются текущей Locale. Для смены языка переключите провайдер и версию каталога после загрузки.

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

Смените локаль с открытым редактируемым полем и проверьте ввод.

[Документация к примеру](/ru/libraries/hooks/#api)

## Проверка результата

Проверьте bidi, plural в Arabic, отсутствие ключа и формат переменных в каждой локали.

## Что поддерживается в FFCrate

Формат сообщений и ленивое подключение языков надо согласовать. ICU/плагины не импортируются автоматически.

[Документация FFCrate](/ru/api/#ffcrate-i18n) · [Первоисточник](https://vue-i18n.intlify.dev/guide/)
