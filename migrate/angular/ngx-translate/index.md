# ngx-translate → FFCrate

Library · Partial coverage

4,660 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/ngx-translate/core)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `TranslateService, TranslateLoader` | Locale and Catalog |
| `translate pipe, onLangChange, instant` | Context<Locale> and the observed image |

## Port the feature

Move the keys, language fallback and substitutions to the FFCrate directory. Switch the locale to the state of the application.

### JSON directories and fallback

Put the keys in the catalogue you're checking and save the fallback rule. For downloadable languages, change the active snapshot after you get the directory.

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

Check the missing key and unsupported tag.

### Pipes and language switching

Replace the pipe with a formatting function out of context. Changing the language updates the associated snapshot and field signatures.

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

Switch the language with the active form and check draft.

[Example reference](/libraries/hooks/#api)

## Verify the result

Check for language change during open dialogue, missing key, and RTL direction.

## What FFCrate supports

Downloaders and handlers of missing translations transfer as an adapter contract.

[FFCrate documentation](/api/#ffcrate-i18n) · [Primary source](https://ngx-translate.org/)
