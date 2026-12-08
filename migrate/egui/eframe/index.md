# eframe → FFCrate

Library · Needs an adapter

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `run_native, NativeOptions, eframe::App` | desktop:: Application and WindowSpec |
| `Storage, App::save` | Versioned image and store |

## Port the feature

Take the eframe:::App::update in Scene and the domain structure, CreationContext to the host assembly point. Move the window settings and persistence keys separately.

### Launch, window and event loop

Transmit the platform config and the window properties to the OS host. The functions that the eframe threw in the update are transferred to Scene.

`desktop.rs`

```rust
use ffcrate::{GlobalId, Node, WindowSpec, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let presented = use_state(|| false);
    let toggle = on_press(|e| presented.update(e, |value| !value));
    let spec = WindowSpec::new("Project inspector", "inspector", 520, 370).custom_chrome(true);

    let window = if *presented.get() {
        view! {
            <Dialog id={GlobalId::new(36)} title={spec.title} on_dismiss={toggle}>
                <Text text={format!("{} × {} · /{}", spec.width, spec.height, spec.route)}/>
            </Dialog>
        }
    } else {
        view! { <Spacer/> }
    };
    view! {
        <Column gap={9.0}>
            <Text text="Secondary window route: inspector" wrap={true}/>
            <Button key={toggle} action={toggle} label="Show window"/>
            {window}
        </Column>
    }
}
```

**Check your changes**

Open and restore the window after the winding.

[Example reference](/libraries/desktop/)

### Preservation of the eframe state

Collect only custom settings, prepare the export version. Recreate native resources when you open.

`versioned_import.rs`

```rust
use std::collections::BTreeMap;

#[derive(Default, Debug, PartialEq, Eq)]
struct Preferences {
    compact: bool,
    limit: u32,
}

fn read_export(fields: &BTreeMap<String, String>) -> Result<Preferences, &'static str> {
    if fields.get("version").map(String::as_str) != Some("1") {
        return Err("unsupported export version");
    }
    Ok(Preferences {
        compact: fields
            .get("compact")
            .ok_or("missing compact")?
            .parse()
            .map_err(|_| "invalid compact flag")?,
        limit: fields
            .get("limit")
            .ok_or("missing limit")?
            .parse()
            .map_err(|_| "invalid page limit")?,
    })
}
```

**Check your changes**

Open save the old version and restore the layout.

## Verify the result

Check out redraw on demand, boot at start, state saving, and a few windows.

## What FFCrate supports

Glow and wgpu eframe modes do not connect as a backend of FFCrate.

[FFCrate documentation](/libraries/desktop/) · [Primary source](https://docs.rs/eframe/latest/eframe/)
