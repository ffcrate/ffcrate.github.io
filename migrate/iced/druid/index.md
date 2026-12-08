# Druid / Piet → FFCrate

Framework · Need an adapter

9,695 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/linebender/druid)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `Data, Lens, WidgetPod` | Scene, Scope and explicit inputs |
| `PaintCtx, Env, LifeCycle` | Graphics, ColorRole and the Effect |

## Port the feature

If a project has historically used Druid, select Data/Lens and Widget lifecycle. Match lens to the model address and Piet Painter to Canvas.

### Data, Lens and WidgetPod

Transfer the Lens projection as a read function and a write action. Determine the subtree ID regardless of the value.

`typed_state.rs`

```rust
#[derive(Clone, Debug, Default, PartialEq, Eq)]
struct Orders {
    selected: Option<u64>,
}

enum Message {
    Select(u64),
    Leave,
}

fn reduce(state: &mut Orders, message: Message) {
    state.selected = match message {
        Message::Select(id) => Some(id),
        Message::Leave => None,
    };
}
```

**Check your changes**

When one field is updated, the other panel maintains its state.

### Piet, Env and the Life Cycle

Translate the theme into roles, draw operations into nodes and vector resources as much as possible, shoot the desired lifecycle in effect and adapter.

`theme.rs`

```rust
use ffcrate::{ColorRole, Node, Theme, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let dark = use_state(|| false);
    let toggle = on_press(|e| dark.update(e, |value| !value));
    let theme = if *dark.get() {
        Theme::Dark
    } else {
        Theme::Light
    };

    view! {
        <Column theme={theme} padding={15.0} gap={9.0} radius={10.0}
                background_role={ColorRole::Surface}>
            <Text text="Project ready" color_role={ColorRole::Positive}/>
            <Button key={toggle} action={toggle} label="Switch panel theme"/>
        </Column>
    }
}
```

**Check your changes**

Compare the theme, drawing and resource release.

[Example reference](/libraries/theme/)

## Verify the result

Check the change in nested structure, focus, clips and IMEs.

## What FFCrate supports

Druid and specialty Piet backends are not included in the runtime.

[FFCrate documentation](/libraries/core/) · [Primary source](https://github.com/linebender/druid)
