# Device preview

Test layout, input and safe areas in browser previews with macOS, Windows, iOS and Android profiles.

Platforms – Web · profiles of macOS, Windows, iOS and Android.

The Wasm preview runs the scene and draws it on Canvas. The selected profile supplies the viewport and safe-area insets.

Try buttons, scrolling, text and gestures in the browser. Confirm system services and native rendering on the target device.

## Quick start

Rust wasm32-unknown-unknown · from root repository

```sh
./scripts/build-docs.sh
```

Open /preview/ on the documentation server. Select the scene, profile and orientation. The scene area is counted by the chosen device.

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};
use ffcrate_preview::{Device, Orientation};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let landscape = use_state(|| false);
    let rotate = on_press(|e| landscape.update(e, |value| !value));
    let orientation = if *landscape.get() {
        Orientation::Landscape
    } else {
        Orientation::Portrait
    };
    let viewport = Device::Ios.viewport(orientation);
    let work = viewport.content();
    let size = format!("iOS: {} × {} px", viewport.size.width, viewport.size.height);
    let area = format!("Content area: {} × {} px", work.width, work.height);

    view! {
        <Column gap={8.0}>
            <Text text={size} bold={true}/>
            <Text text={area}/>
            <Button key={rotate} action={rotate} label="Change orientation"/>
        </Column>
    }
}
```

## Usage

```rust
use ffcrate::{Node, component, hooks::Scope, view};
use ffcrate_preview::{Device, Orientation};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let landscape = use_state(|| false);
    let rotate = on_press(|e| landscape.update(e, |value| !value));
    let orientation = if *landscape.get() {
        Orientation::Landscape
    } else {
        Orientation::Portrait
    };
    let viewport = Device::Ios.viewport(orientation);
    let work = viewport.content();
    let size = format!("iOS: {} × {} px", viewport.size.width, viewport.size.height);
    let area = format!("Content area: {} × {} px", work.width, work.height);

    view! { <Button key={rotate} action={rotate} label={area}/> }
}
```

## Rust API

### Profiles

- [`Device`](/api/rust/ffcrate_preview/enum.Device.html) Platform Profiles and Canvas Free Area.
- [`Orientation`](/api/rust/ffcrate_preview/enum.Orientation.html) - Portrait and landscape placement.
- [`Viewport::content`](/api/rust/ffcrate_preview/struct.Viewport.html#method.content) Calculates the workspace taking into account the safe area.

### Host and events

- [`Preview::paint`](/api/rust/ffcrate_preview/struct.Preview.html#method.paint) Drawing and application of effects after installation.
- [`Preview::dispatch`](/api/rust/ffcrate_preview/struct.Preview.html#method.dispatch) Transfer of user and platform events.
- [`Preview::configure`](/api/rust/ffcrate_preview/struct.Preview.html#method.configure) Update the profile, theme and movement preferences.

## Limitations

- Canvas paint a tree FFCrate in the geometry of the selected profile. System dialogues, hardware sensors behavior and system font accuracy are verified in the target OS.
