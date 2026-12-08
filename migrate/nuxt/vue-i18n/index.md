# Vue I18n → FFCrate

Library · Partial coverage

2,723 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/intlify/vue-i18n)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `createI18n, t, plural, fallbackLocale` | Locale, Catalog and Plural |
| `d(), n(), locale.value, lazy messages` | Locale and a snapshot of settings |

## Port the feature

Export message keys, understandable values and plural/select rules. Adapt the format to the ffcrate-i18n directory, save language fallbacks and date formatting.

### Catalogues, fallback and plural

Put the keys in a verifiable directory. Compare the plural forms and the fallback for missing translations.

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

**Check your changes**

Check 0, 1, 2 and 5 and the unfamiliar locale tag.

### Formats and dynamic locale

The date and number are formatted by the current Locale. To change the language, switch the provider and the directory version after downloading.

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

**Check your changes**

Change the locale with the open editable field and check the input.

[Example reference](/libraries/hooks/#api)

## Verify the result

Check bidi, plural in Arabic, lack of key and variable format in each locale.

## What FFCrate supports

Message format and lazy language connectivity need to be aligned. ICU/plug-ins are not automatically imported.

[FFCrate documentation](/api/#ffcrate-i18n) · [Primary source](https://vue-i18n.intlify.dev/guide/)
