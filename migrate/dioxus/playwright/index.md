# Playwright → FFCrate

Tool · Need an adapter

101,704 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/microsoft/playwright)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `getByRole, click, expect` | Node semantics, roles and events |
| `test fixtures, page.goto, context.setOffline` | published web-artifact and Testkit |

## Port the feature

Leave the browser tests at the edge of the web artifact. Change the locators to the FFCrate role/signature and repeat the pre/post hydration test. For native scenes, use the FFCrate Testkit and runs on devices.

### Locaters and Events After Hydration

Leave Playwright in dev. Stable roles and available names will make it easier to repeat the test after changing the tree.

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

**Check your changes**

Find the button by role and name and confirm the change in text.

[Example reference](/components/button/)

### SSR, Back and Offline

Save E2E for the browser host, native scripts run Testkit. Compare HTML before downloading Wasm and after the first event.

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

**Check your changes**

Open the direct path and click Back in the regular and installed offline application.

[Example reference](/libraries/web/)

## Verify the result

Run direct links, Back, SSR, offline, keyboard and screenshots on different engines.

## What FFCrate supports

Playwright is appropriate as a development tool. Application packages do not depend on it.

[FFCrate documentation](/guides/web/) · [Primary source](https://playwright.dev/docs/intro)
