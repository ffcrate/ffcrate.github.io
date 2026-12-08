# SnapKit → FFCrate

Library · Partial coverage

20,345 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/SnapKit/SnapKit)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `makeConstraints, edges, priority` | View, grid, padding, dimensions |
| `updateConstraints, remakeConstraints` | Size shot, View props |

## Port the feature

Convert makeConstraints and updateConstraints to size resolution, indentation and space allocation in View. Save different layouts for compact and wide mode.

### Restrictions and accommodation

First, express the main axis and indentations, and decompose the complex mutual constraints of the group into nested containers.

`layout.rs`

```rust
use ffcrate::{ColorRole, Node, Track, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let wide = use_state(|| true);
    let toggle = on_press(|e| wide.update(e, |value| !value));
    let columns = if *wide.get() {
        vec![Track::Pixels(108.0), Track::Fr(1.0)]
    } else {
        vec![Track::Fr(1.0)]
    };

    view! {
        <Column gap={12.0}>
            <Grid columns={columns} gap={8.0}>

                <Text text="Project Atlas" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Design" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Project Nova" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Research" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
            </Grid>
            <Button key={toggle} action={toggle} label="Change column count"/>
        </Column>
    }
}
```

**Check your changes**

Compare the narrow and wide versions of the screen.

[Example reference](/libraries/layout/)

### Dynamic constraints and resize

Switch the layout to the agreed window shot. If the geometry is animated, set the transition time separately.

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

Turn the device and check where the threshold of the new layout passes.

[Example reference](/libraries/hooks/#api)

## Verify the result

Check the large text, different widths, transition between orientations and keyboard boundaries.

## What FFCrate supports

For arbitrary restrictions between tree branches, explicit dimensional calculations or a native representation adapter will be needed.

[FFCrate documentation](/libraries/layout/) · [Primary source](https://snapkit.github.io/SnapKit/)
