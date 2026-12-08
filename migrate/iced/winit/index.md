# winit → FFCrate

Library · Needs an adapter

6,317 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/rust-windowing/winit)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `ApplicationHandler, WindowAttributes` | Application, WindowSpec, teams |
| `WindowEvent, ScaleFactorChanged, RedrawRequested` | Events, ViewportSnapshot, invalidation |

## Port the feature

Write down WindowEvent events, event loop and system window types. Translate viewport, pointer, keys and lifecycle to Application/Scene. For an additional host, you can implement Canvas and transfer events.

### Event loop and window attributes

Set a single owner of the cycle and translate windows by name and mode. If the winit is saved, embed the scene across the host boundary.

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

Create two windows and close one without finishing the other.

[Example reference](/libraries/desktop/)

### Events, scale factor and focus

Link resize, DPI and orientation to a single shot. Redraw request after changing the model or host geometry.

`use_viewport.rs`

```rust
#[cfg(all(feature = "dimensions", feature = "orientation"))]
fn geometry_status(cx: &mut ffcrate::hooks::Scope<'_>) -> ffcrate::Node {
    let status = match cx.use_viewport() {
        Some(snapshot) => format!(
            "{} px · {:?} · revision {}",
            snapshot.dimensions.content().width(),
            snapshot.orientation.screen,
            snapshot.revision
        ),
        None => "Waiting for window measurement".to_owned(),
    };
    ffcrate::view! { <Text text={status} /> }
}
```

**Check your changes**

Move the window to another screen and check the text and hit testing.

[Example reference](/libraries/hooks/#api)

## Verify the result

Check close/suspend/resume, DPI, clipboard, IME input and cursor on each OS.

## What FFCrate supports

Own FFCrate hosts have a narrower matrix of platforms.

[FFCrate documentation](/libraries/desktop/) · [Primary source](https://docs.rs/winit/latest/winit/)
