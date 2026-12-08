# react-native-safe-area-context → FFCrate

Library · Can be moved

2,772 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/AppAndFlow/react-native-safe-area-context)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `SafeAreaProvider, useSafeAreaInsets` | `Scope::use_safe_area, SafeArea` |
| `initialWindowMetrics, metrics update` | `use_viewport, ViewportSnapshot` |

## Port the feature

Translate the provider and hooks insets to the safe-area FFCrate image. Pass the edges already used to the nested trees and add the indentation once.

### Border of the safe area

Check where the OS or parent has already consumed the edge. Add only the remaining insets and your own padding.

`use_safe_area.rs`

```rust
#[cfg(feature = "safe-area")]
fn inset_panel(cx: &mut ffcrate::hooks::Scope<'_>) -> ffcrate::Node {
    let insets = cx
        .use_safe_area()
        .unwrap_or(ffcrate::SafeArea::ZERO)
        .insets();
    let padding = ffcrate::Edges {
        top: insets.top() + 12.0,
        bottom: insets.bottom() + 12.0,
        left: insets.left() + 12.0,
        right: insets.right() + 12.0,
    };
    ffcrate::view! {
        <View class="bg-canvas" padding_edges={padding}>
            <Heading level={1} text="Orders" />
        </View>
    }
}
```

**Check your changes**

Check the top area with the cutout and no double indentation.

[Example reference](/libraries/hooks/#api)

### First frame and turn

Before the first measurement, use the chosen fallback. After turning, take a consistent picture if the decision depends on both size and orientation.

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

Compare cold entry, rotation, and system size change of text.

[Example reference](/libraries/hooks/#api)

## Verify the result

Check the first frame, turn, screen cutout and keyboard. Separately compare snapshot to the host.

## What FFCrate supports

Distribution of indentations between system and own panels is determined by the application.

[FFCrate documentation](/api/#ffcrate-safe-area) · [Primary source](https://appandflow.github.io/react-native-safe-area-context/)
