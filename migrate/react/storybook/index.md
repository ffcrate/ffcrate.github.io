# Storybook → FFCrate

Tool · Partial coating

91,873 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/storybookjs/storybook)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `CSF, args, decorators` | scene, history inputs, fixture |
| `play, viewport, addons` | FFCrate Testkit and Storybook by Host |

## Port the feature

Move each CSF story to a Scene with predictable data and options. Use a shared directory for desktop and DOM, write platform scripts where you want them.

### Stories and parameters

Replace args with typed inputs, decorators with the general scene shell, and highlight the previous loading/empty/error states as options.

`storybook.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};
use ffcrate_gallery_scene::catalog::{Availability, Platform, Story};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let web = use_state(|| true);
    let switch = on_press(|e| web.update(e, |value| !value));
    let host = if *web.get() {
        Platform::Web
    } else {
        Platform::Desktop
    };
    let status = Story::new(
        90,
        "Project",
        "Project",
        "Project status",
        Availability::Shared,
        |_| Vec::new(),
    );
    let windows = Story::new(
        91,
        "Windows",
        "Windows",
        "Window controls",
        Availability::Native,
        |_| Vec::new(),
    );
    let entries = [status, windows]
        .into_iter()
        .filter(|story| story.available(host));
    let label = if *web.get() {
        "Host: Web"
    } else {
        "Host: Desktop"
    };

    let rows: Vec<_> = entries.map(|story| view! { <Text text={story.title} /> }).collect();
    view! {
        <View class="gap-2">
            <Text class="font-bold" text="Stories for the selected host" />
            <View class="gap-2">{rows}</View>
            <Button key={switch} action={switch} label={label}/>
        </View>
    }
}
```

**Check your changes**

Open a direct link to the error state and repeat on the native host.

[Example reference](/libraries/storybook/)

### Interactions, images and platforms

Link the script to a node or role name and a fixed size. For platform examples, document the host supported.

`preview.rs`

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

**Check your changes**

Check the focus, clicks and frame of one story on the claimed platforms.

[Example reference](/libraries/preview/)

## Verify the result

Check the history URL, theme, keyboard and availability. Link the comparative frame to the host and size.

## What FFCrate supports

The controllers, decorators and addons from JS don't load. Take the history settings and Testkit instead.

[FFCrate documentation](/libraries/storybook/) · [Primary source](https://storybook.js.org/docs/writing-stories)
