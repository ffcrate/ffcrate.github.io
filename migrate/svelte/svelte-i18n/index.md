# svelte-i18n → FFCrate

Library · Partial coverage

1,378 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/kaisermann/svelte-i18n)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `init, addMessages, $format` | Locale, Catalog and Locale Fallback |
| `locale.set, waitLocale, dictionary` | Context and photo uploading |

## Port the feature

Transfer your message dictionaries, locale store, and fallback to the FFCrate directory, and define the swap format, currencies, dates, and language of the first SSR frame.

### Dictionary registration and formatter

Save namespace keys and fallback. Check the different shapes of the number using old fixtures.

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

Open the page in two languages and check the numbers.

### Change locale and async messages

Update the area once the dictionary is ready. For SSR, pass the first locale along with the data to avoid changing the signature when hydrating.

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

Open the first HTML in the desired language and change the locale from the form.

[Example reference](/libraries/hooks/#api)

## Verify the result

Check the language when directly logging in to the URL and after downloading Wasm. Add the RTL test, plural and unknown key.

## What FFCrate supports

For complex messages, first match the original ICU syntax with the local directory formats.

[FFCrate documentation](/api/#ffcrate-i18n) · [Primary source](https://github.com/kaisermann/svelte-i18n)
