# Vite → FFCrate

Tool · Need an adapter

84,356 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/vitejs/vite)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `import.meta.env, dev server, HMR` | Rust/Wasm build, dev site, host configuration |
| `base, publicDir, dist` | FFCrate Exports and Static Resource Tracks |

## Port the feature

Save the URL base, alias, variables, and asset strategy. For Rust/Wasm, start with the FFCrate export script, and leave the existing Vite for the JS part until it is output.

### Build a client, env and proxy

Move proxies, public variables, and the Web entry point separately. Rust/Wasm and native dev mode have their own update steps.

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

Run a local route with a relative API and proven origin.

[Example reference](/libraries/web/)

### Assets, base and release

Check the root of the site and the caching policy. Put the public assets in the export or explicitly pass on to the collector.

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

**Check your changes**

Open a deep URL, update the page, and compare the loading of the font and picture.

[Example reference](/libraries/pack/)

## Verify the result

Check build without Vite, resource URLs, origin SSR substitution, and disable dev-only env keys.

## What FFCrate supports

The Vite and JS HMR plug-ins only work on their own tree.

[FFCrate documentation](/guides/web/) · [Primary source](https://vite.dev/guide/)
